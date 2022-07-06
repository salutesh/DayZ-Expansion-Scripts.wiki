This page is a work in progress and by no means complete.

# Naming conventions (that we unfortunately have to live with)

`Class` is not a class, but an instance (why isn't it named `Instance` then?)

`typename` is a class

# Naming consistency (or lack thereof)

`<instance>.Type()` returns a `typename` (class)

`<instance>.GetType()` returns the config.cpp entry class name as string

`<instance>.Type().ToString()` is the same as `<instance>.ClassName()`, so use the latter

# Annoyances

foreach cannot be used directly on iterables returned by getters, you have to assign to a variable first.

```c
class MyClass
{
    autoptr TStringArray m_Test = {"A", "B"};

    TSTringArray GetTest()
    {
        return m_Test;
    }

    void Test()
    {
        foreach (string t: GetTest())
        {
            //! will throw NULL pointer exception on 2nd item
        }
    }

    void Test2()
    {
        foreach (string t: m_Test)
        {
            //! fine
        }
    }

    void Test3()
    {
        TStringArray test = GetTest();
        foreach (string t: test)
        {
            //! fine
        }
    }
}
```

# Bugs

Segfault on numerous language constructs that would be perfectly fine in any other programming language.

Example:

```c
class MyClass
{
    bool m_IsInside[3];

    void Test(int index, vector a, vector b, float distSq)
    {
        m_IsInside[index] = vector.DistanceSq(a, b) <= distSq;  //! Segfault
    }

    void Test(int index, vector a, vector b, float distSq)
    {
        bool isInside = vector.DistanceSq(a, b) <= distSq;
        m_IsInside[index] = isInside;  //! fine
    }
}
```

Empty #ifdef/#ifndef blocks can hard crash the game (segfault). This is also true if the only contents are comments.

```c
#ifdef FOO
// Game will crash
#endif
```

# Game quirks

`GetGame().IsClient()` returns false on client during load, use `!GetGame().IsDedicatedServer()` instead.

`GetGame().IsServer()` returns true on client during load, use `GetGame().IsDedicatedServer()` instead (unless you want to support offline/singleplayer mode as well).