# Project Structure

This project is split into the **frontend** and **backend**.

- Frontend is stored in `src/`
  - Contains all react pages/components
  - Utilities to connect to database + authentication as a user
- Backend is stored in `backend/`
  - Contains all of the database files
    - Contained in sorted directory structure `backend/[gamemode]/[language]/file`
    - Each file is paired with a metadata file (title, desc, source)
  - Scripts to generate tokens + upload tokens to database

## Frontend

The frontend is what the user experiences on [algotype.net](https://algotype.net). The structure follows the classic Next.js process of each page being its own directory.

```python
src
├── app                        # website pages
│   ├── account
│   ├── auth
│   │   └── callback
│   │       └── route.js       # the route used for auth codes
│   ├── files                  # files gamemode
│   │   └── [slug]             # dynamic link for each unique typing test
│   ├── ...                    # other pages/gamemodes
│   ├── login
│   ├── signup
│   ├── globals.css
│   └── layout.js
├── components                 # reusable ui components
│   ├── auth
│   ├── effects
│   ├── graphs
│   ├── layouts
│   ├── seo
│   ├── tables
│   │   └── utils
│   ├── typing
│   │   ├── hooks
│   │   └── utils
│   └── ui
├── data
├── lib
└── middleware.js              # sits between server and user (for auth purposes)
```

The `lib/` contains all of the user authentication helpers and allows the user to authenticate with the site.

```python
src/lib
├── auth.js                    # handle signup auth
├── history.js                 # get data from history table
├── supabaseClient.js          # user side auth
├── supabaseServerClient.js    # server auth
└── utils.js                   # bunch of misc utility functions
```

## Backend

The backend has all of the files that will go into the database. Each file is nested within a `gamemode` and `language` and also has a `.meta` pair with extra information like a title, description, and source link.

The scripts are used to first generate tokens using [Prismjs](https://prismjs.com/) to tokenize the files into JSON that can be parsed during the typing test. These tokens are then uploaded to the main database (using a admin key in `.env`)

```python
backend
├── data
│   ├── algorithms
│   └── files
│       ├── python
│       └── cpp
│           ├── test.cpp
│           ├── test.cpp.meta
│           └── ...
├── tokens
│    ├── algorithms
│    └── files
│        ├── python
│        └── cpp
│            ├── test.json
│            └── ...
└── scripts
    ├── generateTokens.js
    └── uploadTokens.js
```