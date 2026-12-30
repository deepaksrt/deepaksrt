name: Build animated tech icons

on:
  workflow_dispatch:
  push:
    paths:
      - make_icons.py
      - .github/workflows/tech-pop.yml

permissions:
  contents: write

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: python3 make_icons.py
      - run: |
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git add assets/tech-pop.svg
          git diff --cached --quiet || git commit -m "Update animated tech icons"
          git push
