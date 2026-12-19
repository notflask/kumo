<h2><img src="./assets/kumo.svg" alt="" width="40" align="absmiddle" />&nbsp;&nbsp;kumo</h2>

**Eine schlanke C++-Bibliothek für HTTP-Server**

Du willst ein paar JSON-Routen oder einen Ordner mit HTML ausliefern, ohne ein großes Framework einzubinden. Mit kumo reichen dafür ein paar Zeilen C++.

### So funktioniert’s

- Routen für GET und POST, auch mit Platzhaltern wie `/api/*`.
- `FileServer` liefert einen Ordner aus, erkennt den Content-Type und blockt Pfade wie `../`.
- Nur POSIX-Sockets und C++20, keine weiteren Abhängigkeiten.

### Installation unter Linux und macOS

```bash
git clone https://github.com/notflask/kumo.git
cd kumo
./scripts/run.sh http_server_example
```

Du brauchst CMake 3.15 oder neuer. Die Tests startest du mit `./scripts/test.sh`.

[Anleitung](docs/ANLEITUNG.md) · [Beispiele](examples/) · [Benchmark](benchmark.cpp) · [Lizenz](LICENSE)
