# js-hw

Source files: [index.html](index.html).

## Check accepted input spelling separately from its numeric value

[script.js](script.js) uses unary `+` on the prompt result before comparing exact weekday numbers. For instance `01` and `1e0` both become 1 and match Monday. If the exercise should accept exactly one digit from 1 to 7, validate the raw prompt text before numeric conversion; otherwise document the intentional acceptance of alternate numeric spellings.
