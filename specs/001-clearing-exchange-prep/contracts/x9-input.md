# X9 Input Contract (provisional)

**Status**: provisional. Built from general knowledge of the X9 image file structure. Neither
ANSI X9.100-187 nor Payments Canada Standard 015 has been read, and the bank has not supplied
the layout of its added records. The item capture system owner must confirm this before
delivery Phase 4.

## Framing

- Each record has a 4-byte length before it.
- Text is EBCDIC by default; ASCII can be configured.
- The first two characters of a record give its type.

## Structure

```text
01 file header
  10 cash letter header          (one or more)
    20 batch header              (one or more; X9 calls this a bundle)
      25 item detail             (one or more)
        26, 28 addenda
        50, 52, 54 image view records (52 holds the image and is skipped)
        68 user records          (the bank's added data)
    70 batch control
  90 cash letter control
99 file control
```

Return records make the file unsupported and it is rejected. Other summary records are
ignored.

## Rejection reasons

| Code | Cause |
|------|-------|
| `MALFORMED_RECORD` | a length or record cannot be read |
| `WRONG_ORDER` | a record is outside its place |
| `INCOMPLETE` | the file ends before its control records |
| `UNSUPPORTED_CONTENT` | return records or an unsupported file type |
| `UNIDENTIFIABLE_ITEM` | no sending institution, business date or sequence number |
| `BATCH_TOTAL_MISMATCH`, `CASH_LETTER_TOTAL_MISMATCH`, `FILE_TOTAL_MISMATCH` | counts or amounts differ |
| `IDENTITY_REUSED` | same file identity as an accepted file, different content |

## Data taken from standard records

Sending institution, business date, item sequence number, amount, drawee institution, and
whether front and back images are present.

## Data needed from the added records

item date (year, month, day optional), item kind, currency, local drawee, payable on demand,
identified as required, value conditions, inter-member purpose, flags, preparation steps done,
image usable results and black and white resolution.

Missing or unreadable values make the item need review. The real field layout is to be
supplied. Until then synthetic files use a layout defined in one class, so it can be replaced
without touching the checks.
