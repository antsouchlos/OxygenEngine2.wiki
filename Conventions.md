# Conventions
## Code Style

See [this issue](https://github.com/antsouchlos/OxygenEngine2/issues/4)

Only the most important aspects of code style are touched upon here. For more specific options, see the `.clang-format` file in the repo root directory.

`clang-format` can be invoked (after installation of course), by running

```shell
clang-format -i <filename>
```

This will automatically choose the `.clang-format` file in the root directory as the configuration file. But be careful, as this will format the file in-place and **replace the file contents** with a formatted version. Alternatively, the IDE can be configured to run this command on a certain key combination.

### Curly Brackets

Curly brackets should always be on the same line.

### Indentation

Use tabs, not spaces. One indentation level is 4 spaces.

### Statement Alignment

Multiple assignments one after the other should be aligned, same goes for
function arguments and template parameters that don't fit on one line.

### Column Limit

The column limit is set to 128.

### Namespaces

The closing curly bracket of a namespace should always be followed by a comment signifying which namespace it belongs to.
Everything inside a namespace should be indented one level (4 spaces).
Where it makes sense, use compact namespaces.

### Other

`else`-blocks of if-statements should always start on the next line.

### Example
```c++
namespace oe { namespace detail {


    void do_smth(int first_arg, int second_arg,
                 int third_arg, int fourth_arg,
                 int fifth_arg, int sixth_atrg) {

        int a                = 0;
        int this_is_some_var = 3;
        char some_name       = 'c';
    }

    template<typename arg_t, typename first_t, typename rest_t,
             class = typename std::enable_if<std::is_base_of<argt_t, some_type>>::type>
    void do_smth2() {
        // ...
    }
    
    class some_class {
    public:
        some_class(int i) {
            init(i);
    
            if (i < 10) {
                // ...
            }
            else if (i > 20) {
                // ...
            }
            else {
                // ...
            }
        }
    private:
        void init(int i) {
            while (i > 0) {
                // ...
            }
        }
    };


}} // namespace oe::detail
```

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
