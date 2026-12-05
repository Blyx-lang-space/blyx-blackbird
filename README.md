<img src="assets/logo.png" width="112" height="112" alt="A charcoal blackbird tilts its head, showing an orange eye ring and bill.">

# Blackbird

Resolve a wall-clock timestamp at a known gap or fold without guessing its offset. This Blyx workflow framework is part of the calendar, scheduling and local time collection.

One wall time can occur twice during a fall-back transition and disappear entirely during a forward jump. Expose the number of valid UTC candidates. [PEP 495, local time disambiguation](https://peps.python.org/pep-0495/)

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-blackbird](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-blackbird.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-blackbird)

## Editor extension

Install **RahulChaube.blyx-blackbird** to run the worked example and use the framework’s function completions in a Blyx file. Open an empty `.blyx` file, enter `blyx-blackbird-demo`, then choose **Blyx: Run File**. [Editor downloads](https://www.blyx-lang.space/packages/blackbird#editor) · [Download the extension](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-blackbird-0.1.0.vsix) · [Starter with framework source](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-blackbird-starter-0.1.0.zip)

## Install and run

Install [Blyx 0.2.1](https://www.blyx-lang.space/download) with a Rust toolchain and host linker for native builds.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-blackbird.git
cd blyx-blackbird
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

[Run the editable browser example](https://www.blyx-lang.space/play?example=package-blackbird) · [Package page](https://www.blyx-lang.space/packages/blackbird) · [Handbook](https://doc.blyx-lang.space/guide/blackbird)

## Import the module

Run this in the directory containing your application's entry file.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-blackbird.git vendor/blackbird
```

```blyx
use vendor::blackbird::blackbird;

fn main() {
    let local = 11000.0;
    let transition = 10000.0;
    let before = 3600.0;
    let after = 0.0;
    let fold = 1.0;
    let result = blackbird_resolve(local, transition, before, after, fold);
    if len(result) == 0 { println!("invalid"); return; }
    let mut i = 0;
    while i < len(result) {
        println!(at(result, i));
        i += 1;
    }
}
```

Expected output

```text
2
11000
0
```

## API

`blackbird_resolve(local, transition, before, after, fold)`

Returns [candidate count, selected UTC, selected offset]. For a gap the latter two values are zero. Fold 0 chooses the earlier occurrence and fold 1 the later. Supply transition data from a trusted timezone database. Invalid arguments and nonfinite results return an empty vector. Integers carried in numeric vectors use the exact range from −(2^53−1) to 2^53−1.

| Argument | Domain |
| --- | --- |
| local | A exact signed integer |
| transition | A exact signed integer |
| before | A exact signed integer |
| after | A exact signed integer |
| fold | A nonnegative exact integer |

## Run the command-line project

Run the example with your own numbers. Vector arguments accept up to 16 comma-separated entries; use `[]` for an empty vector. The imported API accepts longer vectors. Invalid arguments return a nonzero exit status.

```sh
blyxc native-run project.blyx -- 11000 10000 3600 0 1
```

## Libraries

- [CivilOffset](https://github.com/Rahulchaube1/blyx-civiloffset/tree/v0.1.0) — Convert a local tick to a candidate UTC tick for a supplied offset.
- [ClockFold](https://github.com/Rahulchaube1/blyx-clockfold/tree/v0.1.0) — Classify a local time around one supplied offset transition.

This release includes identical copies of both library modules so a tagged clone can build offline.

## Verification and contributions

The regression suite in [tests.blyx](tests.blyx) checks the example, boundary cases and invalid inputs. Include a short reproducer and your compiler version in [an issue](https://github.com/Rahulchaube1/blyx-blackbird/issues). The source is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE). The [artwork notice](assets/NOTICE.txt) records credits for earlier editions.

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/blackbird/verify_install.blyx
```

On success it prints `blackbird: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the installed implementation with its reference inputs and edge cases.

To call the 9 checks from your own Blyx test program, import `vendor::blackbird::verification` and call `blackbird_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `blackbird_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Batch records

Import `vendor::blackbird::batch` and call `blackbird_batch_record(row)` to apply `blackbird_resolve` to one tab-separated record. The columns, in order, are `local`, `transition`, `before`, `after`, `fold`. Numeric vector fields use comma-separated finite numbers or `[]`. The result starts with zero followed by the operation's numeric output. Boolean decisions use 1 and 0. A positive first value gives the one-based index of a malformed field. Status −1 identifies the wrong column count and −2 an empty vector result from the domain operation.

To process a UTF-8 file, run `blyxc native-run vendor/blackbird/batch_cli.blyx -- vendor/blackbird/batch_sample.tsv` from the extracted Nest package. The first line must match `blackbird_batch_header()`. Every following physical line produces its line number, status and any output fields. The command continues past rejected rows, then exits with 0 for success, 1 for row errors, or 2 for an incorrect header or missing file. It reads one file into memory.

<!-- blyx-window-api -->
## Read named TSV columns

The batch command also accepts a wider table with the required columns in any order. For this operation include `local, transition, before, after, fold`. Extra fields such as a trace identifier are ignored. Missing or repeated required column names reject the header. A row with a different physical field count receives status −1, and subsequent rows still run. Field-specific errors use the original operation's parameter order.

For imports, call `blackbird_bind_columns(header)` once and pass the result to `blackbird_bound_record(binding, row)` from `vendor::blackbird::window`. An empty binding signals an invalid header. Run `blyxc native-run vendor/blackbird/batch_cli.blyx -- vendor/blackbird/window_sample.tsv` to try a reordered export.

## Import UTF-8 spreadsheet exports

The TSV reader now accepts a UTF-8 byte order mark at the start of the header, including spreadsheet exports with reordered columns. Column names and row data retain their original contents.
