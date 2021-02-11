# Attributes

## Width
```dart
SnapchatSticker().width;
```
Override width of the sticker (Defaults to image's width).

**Type**: double

## Height
```dart
SnapchatSticker().height;
```
Override height of the sticker (Defaults to image's height).

**Type**: double

## Horizontal Pos
```dart
SnapchatSticker().x;
```
The horizontal position of the sticker between 0.0 - 1.0 (Defaults to 0.5).

**Type**: double

## Vertical Pos
```dart
SnapchatSticker().y;
```
The vertical position of the sticker between 0.0 - 1.0 (Defaults to 0.5).

**Type**: double

## Rotation
```dart
SnapchatSticker().rotation;
```
The clockwise rotation of the sticker between 0.0 - 360.0 (Defaults to 0.0).

**Type**: double

## Path
```dart
SnapchatSticker().path;
```
The path to the sticker image, relative to the `assets` folder.

**Type**: String

# Methods

## To JSON
```dart
SnapchatSticker().toJson();
```
Returns a JSON object with the sticker's attributes.

**Parameters**:

**Returns**: Map\<String, dynamic\>