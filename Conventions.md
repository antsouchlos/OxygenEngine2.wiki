# Conventions
## Code Style
## Identifier Naming Convention

See [this issue](https://github.com/antsouchlos/OxygenEngine2/issues/3)

### General

No function or class name should ever be prefixed with e.g. `oe_`, `csl_`, etc. Instead simply use namespaces. And never ever start
any identifier with an underscore.

### Functions

Function names should be written in `snake_case`. This applies to both **free** and **member functions**.

### Classes

All class names should be written in `snake_case`.

#### Member variables

Member variables should be suffixed with an underscore to signify they are class members, not local variables.

### Template Parameters

There is no distinction between class and function template parameters.

All template parameter names should be written in `snake_case`. Type template parameters should be suffixed with `_t`, non-type template parameters should be prefixed with `t_`:

### Namespaces

Namespace names should be written in `snake_case`.

### Example

```c++
namespace oe {


void do_smth() {
    // ...
}

template<typename arg_t>
class some_class {
public:
    void some_action() {
        // ...
    }

    template<int t_value>
    void some_function() {
        // ...
    }
private:
    int member_;
}


} // namespace oe
```

## Branch naming and version control

See [this issue](https://github.com/antsouchlos/OxygenEngine2/issues/5)

### Branch naming

New branches should be named according to the following pattern:

```
dev/*     - Continuous development
feature/* - Introduction of some feature
tidy/*    - Tidying up (Code style, naming conventions, ...)
hotfix/*  - Introducing quick fixes for bugs
```

### Version control

The workflow should always be the following:

1. Create a new branch from `master` and name it as shown above
2. Implement the desired feature / Perform the desired action
3. Merge `master` into the current branch
4. Create a pull request
