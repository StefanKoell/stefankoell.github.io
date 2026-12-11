---
title: Restoring Window Bounds on macOS in Avalonia
comments: true
date: 2026-12-11
tags:
    - Avalonia
    - macOS
    - Window
---

Restoring a saved window size in Avalonia's `OnOpened` looks harmless until you drag the window to another display on macOS and watch it suddenly snap back to its default size. Here is why AppKit does that and how to fix it.

<!--more-->

## Introduction

Most desktop applications remember their window position and size across restarts. A common pattern in Avalonia is to define a reasonable default size in XAML, save the current bounds in `OnClosing`, and restore them in `OnOpened`:

```xml {linenos=table}
<Window xmlns="https://github.com/avaloniaui"
        Width="1200"
        Height="800">
    <!-- ... -->
</Window>
```

```csharp {linenos=table}
protected override void OnOpened(EventArgs e)
{
    base.OnOpened(e);
    RestoreWindowBounds();
}
```

On Windows and Linux this works well enough.

On macOS, however, it introduces a surprisingly bizarre multi-monitor bug. Suppose the window defaults to `1200×800` (as shown in the XAML above), and `RestoreWindowBounds()` restores it to `1600×950` on startup. The window opens at `1600×950` and everything looks completely normal. Then you grab the title bar with the mouse and drag the window to a second display — even an identical monitor with the exact same resolution and scale factor.

The moment you release the mouse button, the window snaps back to `1200×800`. Drag it back to the original display and it snaps right back to `1600×950`.

Even stranger: if you first drag a window corner to resize it manually, the problem disappears completely and moving the window between displays keeps its size.

## What macOS AppKit Is Doing

At first glance, this looks like a DPI scaling issue or an Avalonia layout bug. Tracing the resize callback using AI when the drag ends tells a different story:

```text
-[NSWindow _endWindowMoveWithEvent:]
  -> -[NSWindow _setFrameAfterMove:]
    -> -[NSWindow(NSScreenLayout) _setFrame:fromAdjustmentToScreen:anchorIfNeeded:animate:]
      -> -[NSWindow _setFrameCommon:display:fromServer:]
        -> -[AutoFitContentView setFrameSize:]
          -> -[AvnView setFrameSize:]
```

Avalonia is not initiating the resize at all — AppKit is.

AppKit maintains per-screen layout state for windows (`NSScreenLayout`) so that moving a window between monitors with different dimensions or resolutions can preserve and adjust its frame. When the native `NSWindow` is initially shown at `1200×800`, AppKit records that initial size.

When `OnOpened` runs immediately afterward and sets `Width` and `Height`, Avalonia's native macOS backend resizes the window programmatically via `[NSWindow setContentSize:]`. Unlike an interactive user resize, a programmatic resize on an already-shown `NSWindow` does not reset AppKit's cached per-screen layout size. As a result, the moment the user drags the window onto another display, `-[NSWindow _setFrameAfterMove:]` restores the stale `1200×800` size from before `OnOpened` ran.

## The Fix

If you create and show a window yourself, you can apply its restored `Position`, `Width`, and `Height` right before calling `window.Show()`.

For the main window (which Avalonia's `IClassicDesktopStyleApplicationLifetime` shows for you) or for a reusable base window class that should cover `Show()`, `Show(owner)`, and `ShowDialog(owner)`, `Window.WindowOpenedEvent` gives you a built-in pre-show hook.

Despite the similar name, `Window.WindowOpenedEvent` fires inside `Window.ShowCore` **before** Avalonia reads `Width` and `Height`, runs the initial layout pass, resizes the native window, or calls `PlatformImpl.Show`:

```csharp {linenos=table}
using Avalonia.Controls;
using Avalonia.Interactivity;

public abstract class RestorableWindow : Window
{
    static RestorableWindow()
    {
        WindowOpenedEvent.AddClassHandler<RestorableWindow>(OnWindowOpening);
    }

    private static void OnWindowOpening(RestorableWindow sender, RoutedEventArgs e)
    {
        if (!ReferenceEquals(sender, e.Source))
            return;

        sender.RestoreWindowBounds();
    }

    protected abstract void RestoreWindowBounds();
}
```

Inside `RestoreWindowBounds()`, set `WindowStartupLocation` to `Manual` before applying the saved `Position`, `Width`, and `Height`:

```csharp {linenos=table}
protected override void RestoreWindowBounds()
{
    var saved = LoadSavedBounds();
    if (saved is null || !IsVisibleOnAnyScreen(Screens.All, saved.Position))
        return;

    WindowStartupLocation = WindowStartupLocation.Manual;

    if (saved.WindowState == WindowState.Maximized)
    {
        WindowState = WindowState.Maximized;
        return;
    }

    WindowState = WindowState.Normal;
    Position = saved.Position;
    Width = saved.Width;
    Height = saved.Height;
}
```

With this change, the native `NSWindow` is sized to `1600×950` and positioned *before* `PlatformImpl.Show` ever displays it. AppKit never sees the `1200×800` default frame on screen, so dragging the window across displays keeps its restored dimensions in every direction.

Using `AddClassHandler<T>` with a `static` handler also avoids per-instance event subscriptions, and checking `ReferenceEquals(sender, e.Source)` ensures the handler only reacts to the window's own opening event since `WindowOpenedEvent` uses `RoutingStrategies.Bubble`.

Moving restoration before `Show` also has two nice side benefits:

- **Better initial DPI scaling:** Avalonia's `SetExpectedScaling` sees the restored `Position` and `WindowStartupLocation.Manual` before the initial layout pass, so multi-DPI setups start with the target monitor's scaling from the first frame.
- **No startup jump:** Avalonia executes the initial layout pass directly at the restored dimensions instead of laying out at the default size and resizing right after showing the window.

## Cross-Platform Notes

A few details are worth keeping in mind if your application targets Windows and Linux alongside macOS:

- **`Screens.All` is already available:** `Window.Screens` is backed by the platform window implementation created in `Window`'s constructor, so checking `Screens.All` inside `WindowOpenedEvent` works before the window is shown.
- **`WindowState.Maximized` before show:** Setting `WindowState = WindowState.Maximized` during `WindowOpenedEvent` works across platforms. Both Avalonia's Win32 backend and its native macOS backend store the requested state when the window is not yet visible and apply it when `Show` runs.
- **Win32 `SetWindowPlacement`:** If your Windows implementation calls the Win32 `SetWindowPlacement` API directly (for instance, to restore a maximized window along with its normal restore rectangle), avoid calling it before `Show()`. Passing `SW_SHOWNORMAL` or `SW_SHOWMAXIMIZED` to `SetWindowPlacement` will show the HWND early before Avalonia finishes its `ShowCore` setup. Keep `SetWindowPlacement` in `OnOpened` on Windows and pre-apply bounds in `WindowOpenedEvent` on non-Windows platforms.

> [!NOTE]
> If you have other secondary or tool windows that restore their own bounds in `OnOpened`, the same macOS AppKit behavior applies to them too. Applying their initial bounds before `Show()` prevents the same cross-display snap-back.

## Conclusion

Restoring window bounds in `OnOpened` is one of those subtle timing assumptions that works fine on Windows and Linux but runs straight into macOS AppKit's per-screen layout cache. Because Avalonia raises `Window.WindowOpenedEvent` at the very start of `Window.ShowCore`, moving your restoration logic there lets the native window appear at its saved size and position from the first frame — fixing the cross-display resize on macOS and eliminating startup flicker in the process.

As always, feedback and improvements are welcome.

> [!NOTE]
> **Disclaimer:** AI was involved in diagnosing and fixing this issue, as well as in drafting and refining this blog post.
