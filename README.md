# exif

[![BloodPkg](https://bloodpkg.org/badge/xxcreepz/blood-exif.svg)](https://bloodpkg.org/pkg/xxcreepz/blood-exif/)

Upright photos for [Blood](https://github.com/anomalyco/blood). Its `image` package leaves the EXIF orientation out on purpose; this one reads it and turns the pixels.

```blood
let picture = image.decode(data, image.Caps {})?
let upright = exif.upright(picture, exif.orientation(data))
```

- `exif.orientation(jpeg) -> u8` gives `1..=8`, and `1` when there is none or the data is damaged. It never fails.
- `exif.upright(picture, orientation)` gives a turned copy; orientations above 4 swap width and height.

Pure Blood: no C, no FFI and no `needs`. JPEG only.

```
blood pkg add github:Xxcreepz/blood-exif@v0.1.0 --name exif
```

MIT licensed.
