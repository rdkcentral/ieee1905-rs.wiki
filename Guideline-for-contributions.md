# Guideline to contribute to IEEE1905 project

Thank you for your interest in contributing to this component coded in Rust! Here are a few guidelines to follow:

1. **Fork the repository** and create your branch from `main`.
2. **Write clear, concise commit messages**.
3. **Include unit tests in the same file where you plan to create the change** you need to cover your code under successful and unsuccessful conditions ensuring that all existing tests pass.
4. **Adhere to coding standards** and ensure your code is well-documented.

# Coding Style

1. **Struct, enums and traits:** PascalCase (e.g., struct MyStruct { ... })
2. **Type parameters:** UpperCamelCase with a single letter (e.g., fn process<T>(input: T) -> Result<T> { ... })
3. **Variables, functions, and methods:** camelCase (e.g., let my_variable = 10)
4. **Constants and static variable:** SCREAMING_SNAKE_CASE (e.g., const MAX_BUFFER_SIZE: usize = 1024)
5. **File names:** snake_case (e.g., bad_dog) for consistency with other RDK-B components.
6. **Indentation:** Use 4 spaces for indentation.
7. **Line Length:** Maximum of 100 characters per line.
8. **Documentation:** Add comments and Rustdoc for all public APIs. Use /// for documentation comments and // for inline comments.

# Cargo dependency Guidelines

1. **Cargo.lock:** Use `Cargo update` any time you update Cargo.toml file.
2. **Licensing:** Dont use any crate that is not AL2 or MIT3 license withou contacting the component owner.
3. **Popularity** Verify that the crates you use are widely use by Rust community, and check you are using the last version.


# Unit Testing Guidelines

1. **Test Framework:** Use `Cargo test` as preferred testing framework specified in the project, using DocTest only to build examples.
2. **Test Coverage:** All methods should be 100% covered including potential failure scenarios, Bug fixes must be covered by unit tests as well.
3. **Naming Conventions for Tests:**
   - Test files should be written in snake_case format.
   - Use a brief description of each test before the TEST directive.
4. **Test Structure:** Each test should follow the Arrange-Act-Assert pattern:
   - **Arrange:** Set up the necessary preconditions and inputs this can be done outside the tst itself.
   - **Act:** Invoke the method or function under test.
   - **Assert:** Verify that the outcome is as expected.
5. **Isolation:** Ensure that tests are independent from each other and do not rely on external services or state. You can use mocks or stubs for dependencies where applicable but the preferred option will be always the closest to the real production environment.
6. **Run Tests Locally:** Before submitting code, ensure all tests pass locally.
7. **Edge Cases:** Consider and include edge cases in your tests to cover boundary conditions, null values, and exceptions.
8. **Test Documentation:** When necessary, include comments in tests to clarify the intent of complex test cases in the brief description is not clear enough.
9. **Performance:** Tests should execute quickly. Avoid long-running operations in unit tests.