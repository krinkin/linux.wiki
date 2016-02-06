```
#define container_of(ptr, type, member) ({                      \
        const typeof( ((type *)0)->member ) *__mptr = (ptr);    \
        (type *)( (char *)__mptr - offsetof(type,member) );})
```
```
struct container {
  int some_other_data;
  int this_data;
}
```
And a pointer **int *my_ptr** to the **this_data** member you'd use the macro to get a pointer to struct container _*my_container_ by using:
```
struct container *my_container;
my_container = container_of(my_ptr, struct container, this_data);
```

[http://stackoverflow.com/questions/15832301/understanding-container-of-macro-in-linux-kernel](http://stackoverflow.com/questions/15832301/understanding-container-of-macro-in-linux-kernel)