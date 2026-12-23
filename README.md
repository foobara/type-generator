# Foobara::TypeGenerator

`foobara-type-generator` generates Foobara custom types/models/entities.

## Installation

Add `gem "foobara-type-generator"` to your Gemfile or .gemspec file and run `bundle install`.

Or run `gem install foobara-type-generator` if playing with it directly in the scripts.

## Usage

You can use the gem to generate a custom type, a model or an entity.

### Custom type

`--type` defaults to `type`, so passing only `--name` generates a custom type. This creates an `email_address` type:

```sh
foob g type -n email_address
```

### Model

You can pass `-t model` to generate a model instead. This creates an `Address` model:

```sh
foob g type -n Address -t model
```

### Entity

You can pass `-t entity` to generate an entity instead. This creates a `User` entity:

```sh
foob g type -n User -t entity
```

### Organization and domain

You can use `-o` (`--organization`) and `--domain` with any of the above to namespace the result. This creates `SomeType` inside the `SomeOrg::SomeDomain` modules and writes it to a matching directory:

```sh
foob g type -n SomeOrg::SomeDomain::SomeType
```

## Contributing

Bug reports and pull requests are welcome on GitHub
at [foobara/type-generator](https://github.com/foobara/type-generator)

To work on an existing issue or submit a Pull Request:

1. Fork the repository and clone it to your local machine
2. Run `bundle install` to install dependencies
3. Run `rake` to ensure that everything works as expected before making any changes
4. Implement your changes
5. Re-run `rake` to make sure that all tests and RuboCop pass
6. Commit your changes, push to GitHub and open a Pull Request for review

## License

This project is licensed under your choice of the Apache-2.0 license or the MIT license.
See [LICENSE.txt](LICENSE.txt) for more info about licensing.
