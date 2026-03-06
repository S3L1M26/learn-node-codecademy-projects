# Message Mixer

A command-line Node.js project that encrypts and decrypts messages using multiple cipher techniques.

This project is from the Codecademy Learn Node.js course and focuses on modular JavaScript in a Node environment.

## What This Project Does

- Defines three reusable cipher functions in `encryptors.js`:
  - `caesarCipher(str, amount)`: shifts letters by a numeric amount.
  - `symbolCipher(str)`: swaps letters/symbols using a lookup map (for example `a` <-> `@`, `s` <-> `$`).
  - `reverseCipher(sentence)`: reverses each word in a sentence.
- Provides two CLI programs:
  - `message-mixer.js`: encrypts one message using a single selected method.
  - `super-encoder.js`: encodes or decodes by chaining all three methods.

## Files

- `encryptors.js`: core cipher logic and module exports.
- `message-mixer.js`: reads command-line arguments, chooses one cipher, reads stdin, outputs encrypted result.
- `super-encoder.js`: applies a multi-step encoding pipeline and inverse decoding pipeline.

## How To Run

Run commands from the `message-mixer` folder.

### Single Method Encryptor

- Symbol cipher:

```bash
node message-mixer.js symbol
```

- Reverse cipher:

```bash
node message-mixer.js reverse
```

- Caesar cipher with amount (example: 4):

```bash
node message-mixer.js caesar 4
```

After running one command, type your message and press Enter.

### Super Encoder

- Encode:

```bash
node super-encoder.js encode
```

- Decode:

```bash
node super-encoder.js decode
```

Type the message and press Enter.

## What It Teaches (Node.js + JavaScript)

- CommonJS modules with `require()` and `module.exports`.
- Separating logic into reusable files.
- Reading command-line arguments via `process.argv`.
- Handling user input from standard input (`process.stdin.on('data', ...)`).
- Writing output and exiting with `process.stdout.write()` and `process.exit()`.
- Function composition and inverse transformations (encode/decode pipelines).
- Basic input validation (`Number.isNaN`) and control flow.

## Notes

- Caesar cipher preserves letter case and leaves non-letters unchanged.
- `symbolCipher` lowercases characters before mapping, so output may lose original capitalization.
- This is an educational project, not production-grade encryption.
