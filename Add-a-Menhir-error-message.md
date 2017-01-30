[work in progress]

Make sure you've followed all the steps to setup your dev environment before continuing.

To add a Menhir error message to Reason you first need to know the error code. You can do this by running the following code: 

```
refmt --parse re --print ast --recoverable false foo.re
```

replace `foo.re` with the actual file that generates the error. This will show the error code that you need.

Next you need to search for this error within reason_parser.messages. Once you found it you need to create add a proper error message.

Run make and 

```
./refmt --parse re --print ast --recoverable false foo.re
```

to see if the change has the desired effect. 

If so create a PR and help out everyone.