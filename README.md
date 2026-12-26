# nile

`nile` is the command-line client of [Nile Markets](https://nilemarkets.com), an onchain FX market. With it you read the
market, ask makers for quotes, and open, roll and close positions. Your own wallet signs everything: `nile` never holds
your key.

> **Test networks only.** Everything you trade with it is play money. Before you trade on a network with real money, take
> a newer version.

> **It may change before mainnet.** The [changelog](https://docs.nilemarkets.com/guide-changelog.html) says what each
> version changed.

> **If you come from 0.3**, install this one first: the contracts are new, and an old version goes on calling the old
> ones without an error. One from crates.io gets no new version, so take it off, as Install says below. The
> [migration notes](https://mcp.nilemarkets.com/migration.md) say what to change, and
> [Joining the testnet](https://docs.nilemarkets.com/guide-joining.html) says whose wallet may trade on it now, and how
> to ask. Where one of these pages asks for a password or a sign-in, you have to be let in first.

## Install

`nile` runs on macOS 11 or later, on Apple silicon and Intel, and on any Linux distribution, on x86-64 and arm64. On
Windows, run it inside WSL, the Linux that `wsl --install` sets up there.

With npm:

```bash
npm install -g @nile-markets/cli
```

If npm answers `EACCES`, its folder belongs to the computer's administrator. Give it one of your own with
`npm config set prefix ~/.local`, put `~/.local/bin` on your `PATH`, and install again.

Or without Node:

```bash
curl -fsSL https://github.com/nil3labs/nile-markets-cli/releases/latest/download/install.sh | sh
```

The script downloads the build for your computer, checks it against its SHA-256, and puts `nile` in `~/.local/bin` and
the licences of its open-source packages in `~/.local/share/doc/nile`. It asks for no administrator rights and collects
nothing. For another place, which then holds both, end the command with `sh -s -- --dir <directory>`. To read it before
you run it, open that address in a browser.

Or download the archive for your computer from the
[releases page](https://github.com/nil3labs/nile-markets-cli/releases), check it against the `SHA256SUMS` file beside it,
and put the `nile` file it holds on your `PATH`. A Mac may block it if a browser downloaded it, so on a Mac take one
of the two ways above.

A bare Linux image needs its `ca-certificates` package before `nile` can open a secure connection.

Check it with `nile --version`. If it prints 0.3, your shell finds an older `nile` first: `cargo uninstall nile-markets-cli`
takes off one that came from crates.io. To update, install it again the same way. To remove it, run
`npm uninstall -g @nile-markets/cli`, or delete the `nile` file and the `~/.local/share/doc/nile` folder; its own
settings are in `~/.nile`.

## Start

1. **Save the network's config file.** `nile` knows no network by itself: it reads the contract addresses, the currency
   pairs and the service addresses from a file the network publishes. For the testnet on Arbitrum Sepolia that is
   `https://mcp.nilemarkets.com/config/arbitrumSepolia.json`. Save it, and name it once:

   ```bash
   export NILE_NETWORK_CONFIG="$PWD/arbitrumSepolia.json"
   ```

   **When the testnet is replaced, its contracts get new addresses.** Save the file again then, or when a service it
   names no longer answers, and take the newest `nile`. The contracts an older file names still stand and still take a
   deposit, so no error tells you: [Updates](https://docs.nilemarkets.com/guide-updates.html) says when a replacement
   comes.

   Every contract your wallet signs for is an address in that file. So each time you save it, check that its
   `addresses` are the ones [the documentation](https://docs.nilemarkets.com/guide-network-addresses.html) lists.

   Where a network asks you to sign in first,
   [getting started with the command-line client](https://docs.nilemarkets.com/guide-cli-onboarding.html) says how, for this
   file and for `nile` itself.

2. **Read the market**:

   ```bash
   nile market maturities
   nile pair state
   ```

3. **Trade.** [Getting started with the command-line client](https://docs.nilemarkets.com/guide-cli-onboarding.html)
   makes the wallet `nile` signs with. [Joining the testnet](https://docs.nilemarkets.com/guide-joining.html) says whose
   wallet may trade on it, and how to ask. If that page asks you for a password, the testnet is open by
   invitation alone, and the same page says where to ask for one. Then `nile rfq create` asks makers for a price,
   `nile rfq watch` shows their quotes, and `nile rfq accept` takes one. Name the pair on every command that trades, as
   in `nile --pair USD/JPY rfq create`: without one it is refused, and nothing is sent.

`nile <command> --help` lists every option of a command. Answers are JSON; add `--format table` to read them yourself.

## Signing

`nile` asks your wallet's own program to sign: any signer that speaks the
[Open Wallet Standard](https://openwallet.sh), `ows` unless you name another with `--signer`. `ows` comes from npm, which
needs Node.js, or by [its maker's own installer](https://github.com/open-wallet-standard/core#install), which doesn't.
That installer can also give the AI agents on your machine a skill for `ows`. Reading the market needs no wallet.
Add `--dry-run` to a command that sends a transaction to see what it would do without sending anything.

## More

- [The guide](https://docs.nilemarkets.com/contract-cli.md): every command, option and answer
- [Nile Markets documentation](https://docs.nilemarkets.com)

MIT licensed. The open-source packages it is built from, and their licences, are in `THIRD-PARTY-NOTICES.txt`.
