Make sure you've followed all the steps to setup your dev environment before continuing: https://github.com/facebook/reason#contributing-to-development.

To add a Menhir error message to Reason you first need to know the error code. To find the error code you can run the following commands from the Reason project root:

```
make
./refmt_impl.native --parse re foo.re
```

This will result in an error message like:

```
File "test2.re", line 4, characters 2-6:
Error: 2665: <UNKNOWN SYNTAX ERROR>
```

Here error code 2665 is the error code that we need to find.

Next we search for this error code within [reason_parser.messages](https://github.com/facebook/reason/blob/master/reason-parser/src/reason_parser.messages). Once you found it you can add a better error message instead of the not so descriptive `<UNKNOWN SYNTAX ERROR>`.

To test the new error message you can run the following commands again:

```
make
./refmt --parse re foo.re
```

Once you like the improved error message you can submit a PR.

If you can't find the corresponding error, `make all_errors` generates all the possible error states, from which you can copy the relevant one over and modify it. More info [here](https://github.com/facebook/reason/pull/1033#issuecomment-276445792)