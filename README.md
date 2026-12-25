<img src=".github/banner.jpg" alt="BookPalm, a Flutter app for browsing Project Gutenberg, drawn as a palm tree made of books" width="100%">

# BookPalm

The [Project Gutenberg](https://www.gutenberg.org) catalogue on your phone, and it keeps working when the connection doesn't. BookPalm gets its books from the free [Gutendex](https://gutendex.com) API, stores what you have seen in SQLite, and falls back on that when you go offline.

| | Online | Offline |
| --- | --- | --- |
| The list | Popular, fiction, history, science, philosophy and children, 32 books a page | The books you loaded before, under an offline banner |
| Finding a book | Search, or filter by language, author years and order | Searches and filters you used before |
| A book's page | Cover, authors, subjects, download count, formats | What was cached |
| Bookmarks | Saved on the device | Still there |

You can see how big the cache is in Settings, clear it, or drop only what is older than 7 days. The app speaks English, Indonesian, German, Japanese, Chinese and Korean.

BookPalm is for finding books. It lists the formats a book comes in, and opening or downloading them is not built in yet.

## Running and testing it

You need Dart SDK 3.8.1 or newer, and no API key.

```bash
flutter pub get
flutter run
```

`make test` runs the unit and widget tests, `make test-coverage` measures them, and `make analyze` and `make format` do what they say.

Looking for something in the code? `lib/data` talks to the API and the cache, `lib/domain` has the use cases, `lib/presentation` the screens and GetX controllers, and `assets/translations` one JSON file per language.

Book data comes from Project Gutenberg through Gutendex. This project is licensed under the MIT License.
