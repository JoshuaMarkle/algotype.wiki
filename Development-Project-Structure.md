## Project Structure

- Frontend is stored in `src/`
    - Contains all react pages/components
    - Utilities to connect to database + authentication
- Backend is stored in `backend/`
    - Have a sorted directory of files for each gamemode (files/algorithms/syntax)
        - Each gamemode is sorted by language
        - Each gamemode have build step -> generate tokens for that gamemode
            - Tokens contain file information + code tokens
    - Scripts to generate tokens + upload tokens to database

```python
src                             # frontend
├── app                         # entry point
│   └── lessons                 # lesson homepage
│       └── [slug]              # dynamic typing test
├── components                  # reusable components
│   ├── ui                      # ui stuff
│   └── typingtest              # typing test stuff
├── utils                       # utilities
└── lib                         # libraries (database stuff)
    └── supabaseClient.js
```

```python
backend                         # backend
├── data                        # data
│   ├── files                   # large files   (group by language)
│   ├── algorithms              # medium files  (group by language)
│   └── syntax                  # snippet files (group by language)
│       ├── python
│       ├── javascript
│       └── cpp
├── data                        # data
└── scripts                     # build scripts
    ├── generateTokens.js       # generate tokens
    └── uploadToSupabase.js     # upload tokens to db
```