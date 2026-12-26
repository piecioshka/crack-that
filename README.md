# crack-that

A small collection of ciphertexts and binary puzzles to crack.

## Puzzles

### [`gchq.txt`](puzzles/gchq.txt)

The first stage of "Can You Crack It?", an online challenge published in 2011 by GCHQ, the British signals intelligence agency, to attract new recruits.

- **Data:** 160 bytes, written as hexadecimal values.
- **Goal:** work out what the bytes are and what they do, then use them to reach the next stage.
- **Hint:** this is not an encrypted message. Try reading it as x86 machine code. Part of the data is missing from the dump and was hidden in the image that showed the puzzle on the original website.

### [`motto.txt`](puzzles/motto.txt)

A ciphertext of unknown origin. The cipher, the key and the plaintext are not known.

- **Data:** 304 bytes, written as hexadecimal values.
- **Goal:** recover the original message.
- **Hint:** the 8-byte sequence `9A EF BD FD BC 9A 2D 74` appears three times in a row near the end. This suggests a block cipher with 64-bit blocks, used in ECB mode.
- **Note:** some zeros are typed as the letter `O` (for example `OC`, `EO`, `OO`). Replace them with `0` before parsing the file.

## License

[The MIT License](https://piecioshka.mit-license.org) @ 2026
