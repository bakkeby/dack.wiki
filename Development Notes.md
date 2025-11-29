On the off chance that I am not the last individual to write a wallpaper setter for X11 I thought
that I would add a few notes on what is involved.

In a multi-monitor setup you have that different monitors may have different resolutions. Placed
side-by-side you have that the monitors combined take up a larger width and height. In X11 we
refer to this total size as the *screen* size.

The theoretical maximum size of this screen size is 32767x32767, due to X11 using 16-bit
unsigned integers to express screen dimensions. The practical limit, however, is often lower
and hardware dependent.

An X11 session will have a *root* window that has this screen size. When you set a wallpaper the
image is drawn on this root window at the coordinates of the given monitor.

In other words wallpapers are not actually set per monitor, but are drawn on the same canvas so
to say making it look like they are set per monitor.

You may have observed this in the past when adding or removing monitors or changing resolutions;
the wallpaper(s) may be offset in a weird way.

Window managers like dwm and dusk stick with one viewport; moving windows into and out of view
when changing tags or workspaces. Other window managers may instead change the viewport to be
in a different place inside the screen size, meaning that when changing workspaces the windows
remain at the same coordinates and the "view" moves around. Due to the limited screen space there
are also a limited number of workspaces in such systems as there are only so many viewports that
you can have depending on how much screen space your monitors take up, but that is getting off
topic.

What I wanted to say is that when the viewport changes the root window simply moves along with it.
So there is no expectation that the wallpaper setter has awareness of viewports and to draw the
same graphics at every possible viewport location or anything like that.

You may have seen or heard of desktop environments that support having different wallpapers
for every virtual desktop. This is mostly just a trick where the background pixmap is
swapped out when the desktop changes.

With that out of the way I wanted to go through some of the gotchas that surprised me when it
comes to actually setting the wallpaper in the context of X11. How hard could it possibly be?

So we have that we need to produce one huge image that contains all the wallpaper graphics for
every monitor. Naturally for this we need to know the coordinates and size of each monitor.
Having worked with dwm a lot I figured the easiest way to get this would be to do what dwm does
and just use `XineramaQueryScreens` and deduplicate the `XineramaScreenInfo` entries.
But, it turns out that using `XRRGetScreenResourcesCurrent` from the newer `Xrandr` library was
both easier and resulted in less code, and you do not need to deduplicate any data.

Now, when setting the wallpaper image there are two methods available.

**1)** write the image directly onto the root window

The old `xsetroot` program does this and one can do this via a `XPutImage` call targeting the
root window. The root window is then painted with these graphics and it will remain permanent
until someone overwrites it, even if you close the connection to the X server.

or

**2)** create a `Pixmap` via `XCreatePixmap` and send that to the root window using
`XSetWindowBackgroundPixmap`

Option 1) is so simple that it would really be the ideal solution here. But, then you find out that
compositors can't read the graphics drawn on the root window and you end up with a pitch black
background if you use a compositor. Well, it would be *technically* possible to read the wallpaper
from the root window, but modern compositors do not and expect a pixmap instead.

Assuming that you want to support compositors then you'll be using method number 2) for setting
the wallpaper.

Great. So you create a pixmap, you draw the wallpapers on that pixmap at the specific coordinates
using `XPutImage` or otherwise, you send that to the root window using `XSetWindowBackgroundPixmap`,
you call `XClearWindow` to make sure the root window is drawn with the new graphics, and you close
the X server connection and exit your program.

Then you find that the background is still pitch black when you use a compositor.

You learn that actually the compositors need to know the ID of the pixmap in order to use it, and
there are two methods that are used to convey this depending on the compositor.

That is either via an atom `_XROOTPMAP_ID` or an atom `ESETROOT_PMAP_ID` stored on the root window.
Naturally you end up setting both. Programs like `feh` also depend on both having the same value
when changing the wallpaper.

Now that compositors can actually read the properties to get the ID of the pixmap containing the
root window background we have that you still get a black background.

And the reason why is that the pixmap no longer exists. You see, the pixmap is associated with the
X display connection that was established when you started the program, and when you close the
connection any resources like pixmaps are freed.

As such the recommended way is to just keep the process running so that it keeps the display
connection alive. But, there must be a better way surely? `feh` for example does not stay running
after having changed the wallpaper.

And yes, there is a solution for this. Before closing the display connection we can add a call to
`XSetCloseDownMode` to tell the X server to keep the pixmap alive after we close the connection.

```c
XSetCloseDownMode(dpy, RetainPermanent);
XCloseDisplay(dpy);
```

And voila the pixmap stays alive after we close the connection and exit the program, and
compositors like picom can read it and we have successfully managed to set the wallpaper.

But, we are not so naive that we are oblivious to the fact that this is going to cause a memory
leak if we just keep on creating pixmaps - how are they cleaned up anyway?

It is the responsibility of the one who created the pixmap to free it. Alright so how do we know
which pixmap to free?

Well, we *did* store the pixmap ID in the `_XROOTPMAP_ID` and `ESETROOT_PMAP_ID` atoms the last
time the program ran, so we can just read both of those properties to get the ID.

Success. Then we can free the pixmap using `XFreePixmap`.

```c
XFreePixmap(dpy, pixmap);
```

On the off chance that some other misbehaving program have made unexpected changes we free the
pixmap ID of both the properties, in the event that they happen to refer to different pixmaps.

We finally have a wallpaper setter that solves all problems. It works both with and without
compositors and we have also ensured that it does not leak memory.

But then, hours or days later down the line, we have that you are no longer able to open more
windows because of the error "Maximum amount of clients reached". Apparently we have something
that is leaking display server connections.

The suspect is your new cocktail of a program, but we *did* call `XCloseDisplay` didn't we?

We made the call to `XSetCloseDownMode(dpy, RetainPermanent)` telling the X server to keep the
pixmap alive after we close the connection. Turns out that the way the X server keeps the pixmap
alive is by keeping the display connection alive. Facepalm. So the call to `XCloseDisplay` doesn't
actually do anything meaningful in the context.

So besides freeing the pixmap we now also need to make sure to clean up the old display connection
from the previous time the program ran as well. But unfortunately we do not have a connection ID or
anything like that to close the previous display connection.

Then we are back to the idea of keeping the program running in the background to make sure the
pixmap is alive and also have a reference to the display connection so that we can close that
gracefully on exit.

Then again, `feh` does not stay running and it does not leak display connections. How does it
handle that then? A read through the source code of that program eventually reveals the solution.

It does a similar thing in that it reads the two aforementioned properties to get the pixmap ID,
but it does not make a call to `XFreePixmap` to free the memory used by the pixmap. Instead it
makes a call to `XKillClient`.

```c
XKillClient(dpy, pixmap);
```

Turns out that [XKillClient](https://tronche.com/gui/x/xlib/window-and-session-manager/XKillClient.html)
will close the display connection that is the owner of the given resource, which in turn results in
the pixmap to be freed as well. So it is not just window references that can be passed to this
function.

That is a rather long journey when considering the simplicity of the first method of just
writing the image directly onto the root window.

The gist of it is:

> Read `_XROOTPMAP_ID` and `ESETROOT_PMAP_ID` properties from the root window
>    - if exists call `XKillClient` on the ID to close the display connection and free the pixmap
>
> Create the new pixmap<br>
> Set the `_XROOTPMAP_ID` and `ESETROOT_PMAP_ID` properties with the new pixmap ID<br>
> Call `XSetWindowBackgroundPixmap` with the new pixmap<br>
> Call `XSetCloseDownMode(dpy, RetainPermanent)` to keep the display connection alive when the program ends
