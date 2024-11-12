# Assigning Rights

Rights flags:

    4 - read    `r`  (binary: 100)
    2 - write   `w`  (binary: 010)
    1 - execute `x`  (binary: 001)

Order of rights is:

  1. user `u`
  2. group `g`
  3. other `o`

## chmod

Setting full rights:

    chmod 754 [-R] <files>

Modifying (adding or removing) rights:

    chmod u+wg-r [-R] <files>
