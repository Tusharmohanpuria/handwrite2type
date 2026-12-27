# HandWrite2Type

HandWrite2Type turns a sheet of handwriting into a font. It was my B.Tech project.

**Part of the project is missing here.** The React frontend and a small Express backend are in this repo. The Python services that make the font, convert documents and write summaries are not.

[![Demo of HandWrite2Type](Demo.gif)](https://youtu.be/4afRhcApeOw)

## What you can do

With only the code in this repo:

- Download a handwriting template as a PDF, in a digital or a printable version.
- Upload a `.ttf` font to a font library with a name and a description.
- Search the library by name or description.
- Preview a saved font with your own text and download it.

With the Python services, which are not included:

- Upload a filled template and get a font back to preview and download.
- Convert a PDF to a Word document, or get a summary of it.

## How it works

- `Frontend/` is a React app styled with Tailwind CSS.
- `Backend/` is an Express API on port 5005. It stores and returns fonts in a MySQL database.
- The frontend calls the missing Python services at `127.0.0.1` on port 5000 (font), 5001 (PDF to Word) and 5002 (summary).

API routes: `GET /api/fonts`, `GET /api/fonts/:fontId`, `POST /api/fonts/upload`.

## Run it

You need Node.js and MySQL. Create a database named `FontDatabase` with a table `Fonts` that has these columns: `font_id`, `font_name`, `description`, `font_file`, `upload_date`. `font_id` must auto increment, `font_file` must be a binary (BLOB) column and `upload_date` needs the current time as its default. There is no SQL script in the repo.

The backend connects to MySQL on `localhost` as `root`. Set the password in the `DB_PASSWORD` environment variable in your shell. The backend does not read a `.env` file.

```bash
cd Backend
npm install
npm start
```

```bash
cd Frontend
npm install
npm start
```

## What I would do next

Add the Python services and a database script, and raise the upload size limit so that larger fonts can be saved.

## Built with

React, Express, MySQL and Tailwind CSS. The Python side used Flask, OpenCV, FontForge, pdf2docx, tabula-py, spaCy (`en_core_web_sm`) and the LaMini-Flan-T5-248M model.
