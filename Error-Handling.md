![Example](https://github.com/sherman5/MeleeModdingLibrary/blob/master/wiki/error.png)

## `error` vs `print`

There are several advantages to calling `error` or rather `THROW_ERROR` over using a simple `print` statement.

* The last error will always be printed, even if the stream crashed due to failed memory allocation.
* `THROW_ERROR` allows you to set an error code
* `THROW_ERROR` automatically includes file name and line number with the message

## Error Codes

[THROW_ERROR](https://sherman5.github.io/MeleeModdingLibrary/group___calls_malloc.html#ga5960c60c0cdb3fcace0ee191e1ddda0b) allows you to send an error code along with the error message. An error code is just a single bit in a 32-bit number. To see the codes already used by the library, look [here](https://sherman5.github.io/MeleeModdingLibrary/error_8h.html#adbffe66045224563fa6323b2a98d811d). This system allows for 32 unique error codes to be active. You can check if an error code has been throw with `ERROR_THROWN(code)`