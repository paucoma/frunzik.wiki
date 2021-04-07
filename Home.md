Welcome to the frunzik wiki!

I am going to document my experience here.


```c
void myprint(double myin, int length)
{
  printf("%f, %d\n",myin, length);
}

DEFINE_PRIVATE_FUNCTION(
  pprint,
  RETURN_NOTHING(myprint, BIND_VALUE_ARG(double, 0),BIND_VALUE_ARG(double, 0))
)
```