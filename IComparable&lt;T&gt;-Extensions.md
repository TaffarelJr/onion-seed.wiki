# Extension methods for [`IComparable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1)

Contains extension methods for the [`IComparable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1) interface, to make it more fluent.

These extension methods are specifically placed in the [`System`](https://docs.microsoft.com/en-us/dotnet/api/system) namespace, to make them available everywhere [`IComparable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1) is used.

### A note about `null`

Because the [`IComparable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1) interface allows for `null` values to be sorted _before_ all other values, these extension methods do not throw exceptions when a `null` value is encountered. Instead, they will perform the requested comparisons and return a result - just as with any other value.

## Table of Contents

- [Extension methods for `IComparable<T>`](#extension-methods-for-icomparablet)
    - [A note about `null`](#a-note-about-null)
  - [Table of Contents](#table-of-contents)
  - [`IsEqualTo<T>(source, other)`](#isequaltotsource-other)
    - [Type Parameters](#type-parameters)
    - [Parameters](#parameters)
    - [Returns](#returns)
  - [`IsNotEqualTo<T>(source, other)`](#isnotequaltotsource-other)
    - [Type Parameters](#type-parameters-1)
    - [Parameters](#parameters-1)
    - [Returns](#returns-1)
  - [`IsLessThan<T>(source, other)`](#islessthantsource-other)
    - [Type Parameters](#type-parameters-2)
    - [Parameters](#parameters-2)
    - [Returns](#returns-2)
  - [`IsLessThanOrEqualTo<T>(source, other)`](#islessthanorequaltotsource-other)
    - [Type Parameters](#type-parameters-3)
    - [Parameters](#parameters-3)
    - [Returns](#returns-3)
  - [`IsGreaterThan<T>(source, other)`](#isgreaterthantsource-other)
    - [Type Parameters](#type-parameters-4)
    - [Parameters](#parameters-4)
    - [Returns](#returns-4)
  - [`IsGreaterThanOrEqualTo<T>(source, other)`](#isgreaterthanorequaltotsource-other)
    - [Type Parameters](#type-parameters-5)
    - [Parameters](#parameters-5)
    - [Returns](#returns-5)
  - [`IsBetween<T>(source, min, max)`](#isbetweentsource-min-max)
    - [Type Parameters](#type-parameters-6)
    - [Parameters](#parameters-6)
    - [Returns](#returns-6)
    - [Exceptions](#exceptions)
  - [`ConstrainToMin<T>(source, min)`](#constraintomintsource-min)
    - [Type Parameters](#type-parameters-7)
    - [Parameters](#parameters-7)
    - [Returns](#returns-7)
  - [`ConstrainToMax<T>(source, max)`](#constraintomaxtsource-max)
    - [Type Parameters](#type-parameters-8)
    - [Parameters](#parameters-8)
    - [Returns](#returns-8)
  - [`ConstrainTo<T>(source, min, max)`](#constraintotsource-min-max)
    - [Type Parameters](#type-parameters-9)
    - [Parameters](#parameters-9)
    - [Returns](#returns-9)
    - [Exceptions](#exceptions-1)

## `IsEqualTo<T>(source, other)`

Returns a value indicating whether `source` is equal to other.

### Type Parameters

- `T` - The type of the objects being compared.

### Parameters

| Name     | Description                                                                                                      |
| -------- | ---------------------------------------------------------------------------------------------------------------- |
| `source` | [`System.IComparable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1)<br>The source value. |
| `other`  | `T`<br>The other value being compared to `source`.                                                               |

### Returns

`true` if `source` is equal to `other`; otherwise, `false`.

## `IsNotEqualTo<T>(source, other)`

Returns a value indicating whether `source` is not equal to `other`.

### Type Parameters

- `T` - The type of the objects being compared.

### Parameters

| Name     | Description                                                                                                      |
| -------- | ---------------------------------------------------------------------------------------------------------------- |
| `source` | [`System.IComparable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1)<br>The source value. |
| `other`  | `T`<br>The other value being compared to `source`.                                                               |

### Returns

`true` if `source` is not equal to `other`; otherwise, `false`.

## `IsLessThan<T>(source, other)`

Returns a value indicating whether `source` is less than `other`.

### Type Parameters

- `T` - The type of the objects being compared.

### Parameters

| Name     | Description                                                                                                      |
| -------- | ---------------------------------------------------------------------------------------------------------------- |
| `source` | [`System.IComparable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1)<br>The source value. |
| `other`  | `T`<br>The other value being compared to `source`.                                                               |

### Returns

`true` if `source` is less than `other`; otherwise, `false`.

## `IsLessThanOrEqualTo<T>(source, other)`

Returns a value indicating whether `source` is less than or equal to `other`.

### Type Parameters

- `T` - The type of the objects being compared.

### Parameters

| Name     | Description                                                                                                      |
| -------- | ---------------------------------------------------------------------------------------------------------------- |
| `source` | [`System.IComparable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1)<br>The source value. |
| `other`  | `T`<br>The other value being compared to `source`.                                                               |

### Returns

`true` if `source` is less than or equal to `other`; otherwise, `false`.

## `IsGreaterThan<T>(source, other)`

Returns a value indicating whether `source` is greater than `other`.

### Type Parameters

- `T` - The type of the objects being compared.

### Parameters

| Name     | Description                                                                                                      |
| -------- | ---------------------------------------------------------------------------------------------------------------- |
| `source` | [`System.IComparable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1)<br>The source value. |
| `other`  | `T`<br>The other value being compared to `source`.                                                               |

### Returns

`true` if `source` is greater than `other`; otherwise, `false`.

## `IsGreaterThanOrEqualTo<T>(source, other)`

Returns a value indicating whether `source` is greater than or equal to `other`.

### Type Parameters

- `T` - The type of the objects being compared.

### Parameters

| Name     | Description                                                                                                      |
| -------- | ---------------------------------------------------------------------------------------------------------------- |
| `source` | [`System.IComparable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1)<br>The source value. |
| `other`  | `T`<br>The other value being compared to `source`.                                                               |

### Returns

`true` if `source` is greater than or equal to `other`; otherwise, `false`.

## `IsBetween<T>(source, min, max)`

Returns a value indicating whether `source` is between `min` and `max` (inclusive).

### Type Parameters

- `T` - The type of the objects being compared. `T` must implement [`IComparable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1).

### Parameters

| Name     | Description                                                                                                      |
| -------- | ---------------------------------------------------------------------------------------------------------------- |
| `source` | [`System.IComparable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1)<br>The source value. |
| `min`    | `T`<br>The minimum value being compared to `source`.                                                             |
| `max`    | `T`<br>The maximum value being compared to `source`.                                                             |

### Returns

`true` if `source` is between `min` and `max` (inclusive); otherwise, `false`.

### Exceptions

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception): `min` is greater than `max`.

## `ConstrainToMin<T>(source, min)`

Returns the larger of either `source` or `min`.

### Type Parameters

- `T` - The type of the objects being compared. `T` must implement [`IComparable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1).

### Parameters

| Name     | Description                                          |
| -------- | ---------------------------------------------------- |
| `source` | `T`<br>The source value.                             |
| `min`    | `T`<br>The minimum value being compared to `source`. |

### Returns

`min`, if `source` is less than `min`; otherwise, `source`.

## `ConstrainToMax<T>(source, max)`

Returns the smaller of either `source` or `max`.

### Type Parameters

- `T` - The type of the objects being compared. `T` must implement [`IComparable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1).

### Parameters

| Name     | Description                                          |
| -------- | ---------------------------------------------------- |
| `source` | `T`<br>The source value.                             |
| `max`    | `T`<br>The maximum value being compared to `source`. |

### Returns

`max`, if `source` is greater than `max`; otherwise, `source`.

## `ConstrainTo<T>(source, min, max)`

Gets the larger of either `source` or `min`, then returns the smaller of either that number or `max`.

### Type Parameters

- `T` - The type of the objects being compared. `T` must implement [`IComparable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable-1).

### Parameters

| Name     | Description                                          |
| -------- | ---------------------------------------------------- |
| `source` | `T`<br>The source value.                             |
| `min`    | `T`<br>The minimum value being compared to `source`. |
| `max`    | `T`<br>The maximum value being compared to `source`. |

### Returns

`min` if `source` is less than `min`, or `max` if `source` is greater than `max`; otherwise, `source`.

### Exceptions

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception): `min` is greater than `max`.
