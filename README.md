# crabst 🦀🗠🚩

cli application to visualize crate download metrics.

## 📦 Installation

```
cargo install crabst
```

## 🔧 Usage

```
Usage: crabst [options]

Options:
    -c, --crate CRATE   get single crate download statistics
    -d, --dependents CRATE DEPENDENTS
                        get crate dependents inpormation
    -u, --user USER     get user download statistics
    -o, --output OUTPUT output format g: graph t: table
    -l, --last LAST     show last n days output
    -h, --help          print this help menu
```

## 🖨️ Output

### Downloads of a user's crates

`-l` adds one column per day, ending today (UTC). The default is 1. `Download Count` is the all-time total. Excerpt:

```text
$ crabst -u orhanbalci -l 3

╭────────────────────┬────────────────┬────────────┬────────────┬────────────╮
│ Crate Name         ┆ Download Count ┆ 2026-12-05 ┆ 2026-12-06 ┆ 2026-12-07 │
╞════════════════════╪════════════════╪════════════╪════════════╪════════════╡
│ easer              ┆        1962040 ┆       1795 ┆       1515 ┆        466 │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌┤
│ emojic             ┆          37141 ┆         22 ┆          6 ┆          7 │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌┤
│ rasciigraph        ┆         152015 ┆        373 ┆        382 ┆        171 │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌┤
│ roughr             ┆          67776 ┆       1059 ┆        855 ┆        381 │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌┤
│ ⋮                  ┆                ┆            ┆            ┆            │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌┤
│ Total              ┆        2717540 ┆       7245 ┆       7298 ┆       2649 │
╰────────────────────┴────────────────┴────────────┴────────────┴────────────╯
```

### Daily downloads of a crate

One row per day for all versions together. `Total` is the all-time count. Excerpt:

```text
$ crabst -c emojic

╭────────────┬────────────────╮
│ Date       ┆ Download Count │
╞════════════╪════════════════╡
│ ⋮          ┆                │
├╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ 2026-12-05 ┆             22 │
├╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ 2026-12-06 ┆              6 │
├╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ 2026-12-07 ┆              7 │
├╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ Total      ┆          37141 │
╰────────────┴────────────────╯
```

```text
$ crabst -c emojic -o g

     29.00    ┤                                           ╭╮
     26.20    ┤                                           ││                             ╭─╮ ╭╮
     23.40    ┤                                           ││                             │ │ ││     ╭╮
     20.60    ┤                                   ╭╮      ││                             │ │ ││     ││
     17.80    ┤╭╮   ╭╮       ╭╮          ╭╮       ││╭╮    ││   ╭╮ ╭╮         ╭╮   ╭╮   ╭─╯ │╭╯│╭╮   ││
     15.00    ┤│╰╮╭─╯│ ╭╮    ││   ╭╮╭─╮  ││ ╭╮ ╭╮ ││││    ││ ╭╮││ ││╭╮╭─╮╭╮╭╮│╰╮  ││ ╭╮│   ││ │││╭╮ ││
     12.20    ┤│ ╰╯  │ ││╭╮  ││ ╭╮│││ │  ││ ││ ││╭╯││╰╮  ╭╯│ ││││ │││││ ││││││ ╰╮ │╰╮│╰╯   ╰╯ ╰╯╰╯│╭╯│
      9.40    ┤│     │ │││╰╮╭╯│╭╯╰╯╰╯ ╰╮╭╯│ │╰─╯││ ╰╯ ╰╮ │ │╭╯│││╭╯││╰╯ ╰╯╰╯││  │ │ ││            ││ │╭
      6.60    ┤│     │╭╯││ ╰╯ ││       ││ │╭╯   ╰╯     │ │ ╰╯ ╰╯││ ╰╯       ││  ╰╮│ ╰╯            ││ ╰╯
      3.80    ┼╯     ╰╯ ╰╯    ╰╯       ╰╯ ╰╯           ╰╮│      ╰╯          ╰╯   ╰╯               ││
      1.00    ┤                                         ╰╯                                        ╰╯
                 emojic total downloads 37141
```

### Dependents of a crate

```text
$ crabst -d svg_path_ops

╭─────────────────┬────────────────╮
│ Crate Name      ┆ Download Count │
╞═════════════════╪════════════════╡
│ roughr          ┆          67776 │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ rough_piet      ┆          32575 │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ rough_tiny_skia ┆           7932 │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ rough_iced      ┆            870 │
├╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ rough_vello     ┆            773 │
╰─────────────────┴────────────────╯
```

## 📝 Notes

- crates.io keeps daily download data for the last 90 days. With `-l` above 90, older days show 0.
- Graph output (`-o g`) is only available with `-c`.
