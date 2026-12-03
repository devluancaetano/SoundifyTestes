# Soundify — Test Suite

![Node](https://img.shields.io/badge/node-18%2B-339933)
![Jest](https://img.shields.io/badge/tested%20with-Jest-C21325)

**Unit and integration tests for Soundify, a Spotify-like music-streaming domain model.**

This is a Software Testing project at UDESC. Each requirement (`RT-UNI-xx` for unit, `RT-INT-xx`
for integration) is traced to concrete test cases (`CT-xx`) written in Jest. Mock data lives
in JSON fixtures.

## What is covered

| Area | Requirements tested |
|---|---|
| Search | Exact and partial title search, artist and album search, **fuzzy matching** for typos (Fuse.js) |
| Playlists | Create and remove songs, unique names, 10,000-song limit, summary after creation |
| Playback & history | Play a selected song, record it in the history, empty-history handling |
| Recommendations | Generated from listening history, with a fallback when there is no history |
| Users | Sign-up followed by authentication, profile editing with email validation |
| Podcasts | Star-rating validation |

## Project structure

```
src/                     Domain classes (Musica, Playlist, Player, CatalogoMusica, Recomendacao, ...)
testes/unitario/         Unit tests, one file per class
testes/unitario/mock/    JSON fixtures (songs, albums, artists, playlists)
testes/integracao/       Integration tests across classes
```

## Running

```bash
npm install
npm test                  # everything
npm run test:unit         # unit tests only
npm run test:integration  # integration tests only
npm run coverage          # coverage report
```

## Current status

Out of 49 test cases, 30 pass, and statement coverage is about 85%. The 19 failing tests point
to gaps between the specification and the implementation, such as `Playlist.removerMusica`
not being implemented yet and the catalog fixture storing plain strings where the code expects objects with a `titulo` field. Surfacing those gaps is what the
suite is for.

## License

[MIT](LICENSE) © Luan Caetano
