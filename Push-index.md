### Prototype
```c
void *push_index_vector(void *vector, size_t index, void *data);
```

### Exemple
```c
// array is [1, 2, 3]
int to_push = 4;
array = push_index_vector(array, 2, &to_push);
// array is [1, 2, 4, 3]

// also works on out of range index
array = push_index_vector(array, 7, &to_push);
// the values between will w=be filled with zeros
// array is [1, 2, 4, 3, 0, 0, 0, 4]
```
