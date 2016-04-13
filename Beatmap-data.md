Information about beatmaps can be retrieved by scripts through the `Beatmap` property.

The beatmap used by scripts has its name displayed in the timeline, you can switch to another beatmap by right clicking the timeline.

## HitObjects
    var hitobjectLayer = GetLayer("HitObjects");
    foreach (var hitobject in Beatmap.HitObjects)
    {
        var hSprite = hitobjectLayer.CreateSprite("sb/pl.png");
        hSprite.Fade(OsbEasing.In, hitobject.StartTime, hitobject.EndTime + 200, 1, 0);
        hSprite.Move(hitobject.StartTime, hitobject.EndTime, hitobject.Position, hitobject.EndPosition);
    }
## Timing and Control Points

All timing points (red lines only) can be retrieved through the `Beatmap`'s `TimingPoints` property. You can also use `GetTimingPointAt(time)` to retrieve the timing point used at a certain time.

The `ControlPoints` property and the `GetControlPointAt(time)` are the same, but return both red and green lines.

## Misc

The `Bookmarks` property will list the times of all bookmarks.