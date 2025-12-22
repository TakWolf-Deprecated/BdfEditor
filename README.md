# BdfEditor

An editor for [Glyph Bitmap Distribution Format (BDF) Fonts](https://en.wikipedia.org/wiki/Glyph_Bitmap_Distribution_Format).

## Publish

```shell
dotnet publish --configuration Release --runtime win-x64
```

```shell
dotnet publish --configuration Release --runtime linux-x64
```

```shell
dotnet publish --configuration Release --runtime osx-arm64
```

```shell
dotnet publish --configuration Release --runtime osx-x64
```

## Dependencies

- [Avalonia](https://avaloniaui.net)
- [Svg.Skia](https://github.com/wieslawsoltes/Svg.Skia)
- [CommunityToolkit.Mvvm](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/)
- [BdfFont.NET](https://github.com/TakWolf/bdffont-dotnet)

## License

[GNU General Public License v3.0](LICENSE)
