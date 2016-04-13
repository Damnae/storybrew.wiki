Information about beatmaps can be retrieved by scripts through the Beatmap property.
## HitObjects
    var hitobjectLayer = GetLayer("HitObjects");
    foreach (var hitobject in Beatmap.HitObjects)
    {
        var hSprite = hitobjectLayer.CreateSprite("sb/pl.png", OsbLayer.Background, OsbOrigin.Centre);
        hSprite.Scale(OsbEasing.In, hitobject.StartTime, hitobject.EndTime + 200, 1, 0.2);
        hSprite.Fade(OsbEasing.In, hitobject.StartTime, hitobject.EndTime + 200, 1, 0);
        hSprite.Move(hitobject.StartTime, hitobject.EndTime, hitobject.Position, hitobject.EndPosition);
        hSprite.Additive(hitobject.StartTime, hitobject.EndTime + 200);
    }
## Timing points
## Misc