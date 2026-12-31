<img src="https://raw.githubusercontent.com/JD3M0N/JD3M0N/main/assets/icon-lens.png" width="72" align="right" alt="">

# Moogle!

**A small web search engine for your own text files.**

First-year programming project, University of Havana.

![Moogle!](moogle.png)

## Features

- Ranking with the vector space model and TF-IDF.
- "Did you mean" suggestions based on edit distance.
- A snippet of each result.

## Getting started

Requires the .NET SDK with .NET 6 support.

1. Put your `.txt` files in `Content`.
2. Run:

```bash
dotnet watch run --project MoogleServer
```

`MoogleEngine` has the search engine and `MoogleServer` the Blazor interface. The interface was provided by the course; the search engine is the part I wrote. The [original assignment](docs/enunciado.md) is in Spanish.

## License

MIT. See [LICENSE](LICENSE).
