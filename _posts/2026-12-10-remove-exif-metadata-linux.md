---
layout: post
title: "How to remove EXIF metadata from photos on Linux"
categories: [linux, tools, tutorial, privacy]
tags: [exif, exiftool, mat2, imagemagick, metadata, photo-privacy, linux-tools, command-line]
description: "Learn how to remove EXIF metadata from photos on Linux with ExifTool, mat2 and ImageMagick: strip GPS, clean whole folders, and keep image quality."
---

Every photo from a phone or camera carries more than the picture. The file also records when it was taken, the camera or phone model, the lens settings and, if location was on, the GPS coordinates of the place. That data is called EXIF metadata, and it goes wherever the file goes: a forum post, a chat message, a listing on a second-hand site.

On Linux, a few free tools read and remove it from the command line. This guide shows how to see what a photo carries, strip all of it or only the location, clean a whole folder, and what to do on a machine where you can't install anything.

Quick answer: run `exiftool -all= photo.jpg` to remove all metadata, or `mat2 photo.jpg` to write a cleaned copy next to the original.

## See what a photo carries

ExifTool is the standard tool for reading and writing metadata. Install it from your distribution's repositories:

```bash
sudo apt install libimage-exiftool-perl # Debian, Ubuntu, Linux Mint
sudo dnf install perl-Image-ExifTool # Fedora
sudo pacman -S perl-image-exiftool # Arch Linux, Manjaro
```

Then list every tag in a file:

```bash
exiftool photo.jpg
```

A phone photo usually prints over a hundred lines. To check only for a location, filter the GPS group:

```bash
exiftool -gps:all photo.jpg
```

If that prints a latitude and longitude, anyone who gets the original file can put it on a map.

## Remove all metadata with ExifTool

```bash
exiftool -all= photo.jpg
```

ExifTool rewrites the file without the metadata and keeps the untouched original as `photo.jpg_original`. The picture itself is not re-encoded, so there is no loss in quality. When you are sure you don't need the backup, add `-overwrite_original`:

```bash
exiftool -all= -overwrite_original photo.jpg
```

One catch: phones often save a photo sideways and add an Orientation tag telling viewers to turn it. Remove that tag and the photo may appear rotated. To strip everything but keep the orientation, copy that one tag back in the same command:

```bash
exiftool -all= -tagsfromfile @ -orientation photo.jpg
```

## Remove only the location

Sometimes the date and camera are useful and only the place is private. Delete just the GPS group:

```bash
exiftool -gps:all= photo.jpg
```

## Clean a whole folder

ExifTool accepts a directory, and `-r` goes into subfolders too:

```bash
exiftool -all= -r ~/Pictures/to-share
```

Run it on a copy of the folder, not on your photo library. The originals are your only record of when and where a picture was taken.

## Use mat2 for photos and documents

mat2 (Metadata Anonymisation Toolkit) is aimed at people who want a file cleaned without learning tag names. It is packaged as `mat2` on Debian, Ubuntu, Fedora and Arch. It handles images and also PDFs, office documents and audio files:

```bash
mat2 --show photo.jpg # list the metadata
mat2 photo.jpg # write photo.cleaned.jpg
```

The original stays as it is, and the cleaned copy gets `.cleaned` in its name. `mat2 --inplace photo.jpg` replaces the file instead.

## ImageMagick's -strip

If you already resize photos with ImageMagick, `-strip` drops the metadata in the same step:

```bash
magick photo.jpg -resize 2000x2000 -strip photo-small.jpg
```

ImageMagick decodes and saves the image again, so a JPG loses a little quality each time. That is fine when you are resizing anyway. To remove metadata alone, ExifTool or mat2 is the better choice.

## On a computer where you can't install anything

A work laptop, a library PC or a family member's Chromebook may not let you install packages. In that case you can [remove metadata from photos in the browser](https://uploadoff.com/image-converter/remove-metadata/) with UploadOff. Drop in JPG, PNG, WebP or HEIC photos, and each row shows what was taken out: location, camera, date taken and the rest of the EXIF, XMP and IPTC data. The cleaning runs in the browser tab, so the photos are not uploaded, and a JPG, PNG or WebP keeps its pixels as they were. iPhone HEIC photos come back as JPG, which also helps on Linux desktops whose image viewers can't open HEIC. You can save the photos one by one or as a ZIP.

## Frequently asked questions

**Do social networks remove metadata when I upload?** Most large ones remove location from the copy they show, but they still receive the original file. Email attachments, chat apps sending "original quality", cloud share links and forums often keep everything.

**Does removing metadata change how the photo looks?** With ExifTool and mat2 on a JPG, no: the image data stays the same. The exception is a photo that relied on the Orientation tag, which may show rotated afterwards.

**How do I stop the phone adding a location?** Turn off location access for the camera app in the phone's privacy settings. Photos already taken still carry their coordinates, so clean those before sharing.

## Next steps

For every tag group and option, see the [ExifTool documentation](https://exiftool.org/exiftool_pod.html). If you are converting the same photos before sharing them, our guide on converting PNG to JPG with ImageMagick covers quality settings and batch conversion.
