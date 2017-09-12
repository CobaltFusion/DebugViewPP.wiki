class Jan
{
  std::unique_ptr<Bar> bar;
};

class Foo
{
public:
  Foo(Bar& bar) 
    : bar(bar) {}
  
  void Purr()
  {
    // use bar, but how do we know Jan didn't trash his bar?
  }

private:
  Bar& bar;
}

int main()
{
  Jan jan; // jan owns a bar
}