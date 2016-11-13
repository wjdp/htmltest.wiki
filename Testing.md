To run the test suite:

```
go test ./... -v
```

Leave out `-v` to keep quiet.

## Colourful

`./test.sh` is a script that colours _PASS_ green and _FAIL_ red. It does however break the exit code for the tests so requires a good eye to spot failed tests.

## Fast

To skip all slow tests, currently just those that use the network, add the `-short` option.