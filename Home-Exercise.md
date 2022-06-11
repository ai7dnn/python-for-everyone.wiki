Welcome to the python-for-everyone wiki!

## comprehension
`[i for i in range(1, 10, 3)]`

`[i+2 for i in range(1, 10, 3)]`

`[i*i for i in range(2, 10, 3)]`

`[i if i%3 == 0 else i/2 for i in range(1, 10, 3)]`

## lambda function & map
`list(map(lambda x: x, list(range(1, 10, 2))))`

`list(map(lambda x: x*x, list(range(1, 10, 2))))`

`list(map(lambda x, y: x + y, list(range(1, 10, 2)), list(range(2, 10, 2))))`

