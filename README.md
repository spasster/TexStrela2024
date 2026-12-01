# TexStrela2024

Django web gallery for photos and videos with albums, tags, shared access, simple image editing and face detection. Built for a Technostrelka-style competition in 2024.

A related project from the same time is [TexStrelra](https://github.com/spasster/TexStrelra), an Android app skeleton.

## Features

- Registration and login with a custom user model (email-based).
- Upload several files at once; photos and videos are listed on separate pages.
- Albums with a list of allowed users; users can be added to and removed from an album.
- Tags on files; file metadata (author, date taken, location).
- Image editing: change, crop, add text over the image.
- Face detection on upload (DeepFace); the result is stored in `Files.face_detected`.
- Download a single file or a whole album as a ZIP archive.

## Tech stack

- Python 3.11, Django 4.2
- MySQL (database `tex-strela`)
- DeepFace, Ultralytics YOLO, OpenCV, Pillow, TensorFlow / PyTorch
- HTML templates, CSS, jQuery, Cropper.js

## Getting started

Target system: Windows 10. The original instructions say Python 3.11.7 is required and the project path must not contain non-Latin characters.

1. Create and activate a virtual environment:
   ```
   python -m venv venv
   venv\Scripts\activate
   ```
2. Install dependencies (the file is named `requirments.txt` in the repo and is UTF-16 encoded):
   ```
   pip install -r requirments.txt
   ```
3. Start a MySQL server and create a database named `tex-strela`. The default connection in `gallery/gallery/settings.py` is user `root` without a password; change it there if yours differs. Set `DJANGO_SECRET_KEY` for anything beyond local use.
4. Apply migrations:
   ```
   cd gallery
   py manage.py makemigrations
   py manage.py makemigrations mainApp
   py manage.py migrate
   ```
5. Run the server:
   ```
   py manage.py runserver
   ```

The first face detection call downloads DeepFace model weights (2-3 minutes, saved to `~/.deepface/weights`). The YOLO weights file `gallery/yolov8x.pt` is excluded from the repo by `.gitignore`.

## Structure

```
gallery/
  gallery/    Django project (settings, urls, custom auth backend)
  mainApp/    models, views, forms, templates
  static/     css, js, fonts, images
  manage.py
requirments.txt
readme.txt    original setup notes (Russian)
```
