# Extension methods for [`IComparable`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable)

Contains extension methods for the [`IComparable`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable) interface, to make it more fluent.

These extension methods are specifically placed in the [`System`](https://docs.microsoft.com/en-us/dotnet/api/system) namespace, to make them available everywhere [`IComparable`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable) is used.

### A note about `null`

Because the [`IComparable`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable) interface allows for `null` values to be sorted _before_ all other values, these extension methods do not throw exceptions when a `null` value is encountered. Instead, they will perform the requested comparisons and return a result - just as with any other value.

## Table of Contents

- [Extension methods for `IComparable`](#extension-methods-for-icomparable)
    - [A note about `null`](#a-note-about-null)
  - [Table of Contents](#table-of-contents)
  - [`IsEqualTo(source, other)`](#isequaltosource-other)
    - [Parameters](#parameters)
    - [Returns](#returns)
    - [Exceptions](#exceptions)
  - [`IsNotEqualTo(source, other)`](#isnotequaltosource-other)
    - [Parameters](#parameters-1)
    - [Returns](#returns-1)
    - [Exceptions](#exceptions-1)
  - [`IsLessThan(source, other)`](#islessthansource-other)
    - [Parameters](#parameters-2)
    - [Returns](#returns-2)
    - [Exceptions](#exceptions-2)
  - [`IsLessThanOrEqualTo(source, other)`](#islessthanorequaltosource-other)
    - [Parameters](#parameters-3)
    - [Returns](#returns-3)
    - [Exceptions](#exceptions-3)
  - [`IsGreaterThan(source, other)`](#isgreaterthansource-other)
    - [Parameters](#parameters-4)
    - [Returns](#returns-4)
    - [Exceptions](#exceptions-4)
  - [`IsGreaterThanOrEqualTo(source, other)`](#isgreaterthanorequaltosource-other)
    - [Parameters](#parameters-5)
    - [Returns](#returns-5)
    - [Exceptions](#exceptions-5)
  - [`IsBetween(source, min, max)`](#isbetweensource-min-max)
    - [Parameters](#parameters-6)
    - [Returns](#returns-6)
    - [Exceptions](#exceptions-6)
  - [`IsBetween(source, min, max)`](#isbetweensource-min-max-1)
    - [Parameters](#parameters-7)
    - [Returns](#returns-7)
    - [Exceptions](#exceptions-7)

## `IsEqualTo(source, other)`

Returns a value indicating whether `source` is equal to other.

### Parameters

| Name     | Description                                                                                                                 |
| -------- | --------------------------------------------------------------------------------------------------------------------------- |
| `source` | [`System.IComparable`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable)<br>The source value.                 |
| `other`  | [`System.Object`](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>The other value being compared to `source`. |

### Returns

`true` if `source` is equal to `other`; otherwise, `false`.

### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception): `other` is not the same type as `source`.

## `IsNotEqualTo(source, other)`

Returns a value indicating whether `source` is not equal to `other`.

### Parameters

| Name     | Description                                                                                                                 |
| -------- | --------------------------------------------------------------------------------------------------------------------------- |
| `source` | [`System.IComparable`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable)<br>The source value.                 |
| `other`  | [`System.Object`](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>The other value being compared to `source`. |

### Returns

`true` if `source` is not equal to `other`; otherwise, `false`.

### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception): `other` is not the same type as `source`.

## `IsLessThan(source, other)`

Returns a value indicating whether `source` is less than `other`.

### Parameters

| Name     | Description                                                                                                                 |
| -------- | --------------------------------------------------------------------------------------------------------------------------- |
| `source` | [`System.IComparable`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable)<br>The source value.                 |
| `other`  | [`System.Object`](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>The other value being compared to `source`. |

### Returns

`true` if `source` is less than `other`; otherwise, `false`.

### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception): `other` is not the same type as `source`.

## `IsLessThanOrEqualTo(source, other)`

Returns a value indicating whether `source` is less than or equal to `other`.

### Parameters

| Name     | Description                                                                                                                 |
| -------- | --------------------------------------------------------------------------------------------------------------------------- |
| `source` | [`System.IComparable`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable)<br>The source value.                 |
| `other`  | [`System.Object`](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>The other value being compared to `source`. |

### Returns

`true` if `source` is less than or equal to `other`; otherwise, `false`.

### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception): `other` is not the same type as `source`.

## `IsGreaterThan(source, other)`

Returns a value indicating whether `source` is greater than `other`.

### Parameters

| Name     | Description                                                                                                                 |
| -------- | --------------------------------------------------------------------------------------------------------------------------- |
| `source` | [`System.IComparable`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable)<br>The source value.                 |
| `other`  | [`System.Object`](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>The other value being compared to `source`. |

### Returns

`true` if `source` is greater than `other`; otherwise, `false`.

### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception): `other` is not the same type as `source`.

## `IsGreaterThanOrEqualTo(source, other)`

Returns a value indicating whether `source` is greater than or equal to `other`.

### Parameters

| Name     | Description                                                                                                                 |
| -------- | --------------------------------------------------------------------------------------------------------------------------- |
| `source` | [`System.IComparable`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable)<br>The source value.                 |
| `other`  | [`System.Object`](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>The other value being compared to `source`. |

### Returns

`true` if `source` is greater than or equal to `other`; otherwise, `false`.

### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception): `other` is not the same type as `source`.

## `IsBetween(source, min, max)`

Returns a value indicating whether `source` is between `min` and `max` (inclusive).

This overload is _not_ preferred, because it must cast `min` to [`IComparable`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable) in order to compare it to `max`.

### Parameters

| Name     | Description                                                                                                                   |
| -------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `source` | [`System.IComparable`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable)<br>The source value.                   |
| `min`    | [`System.Object`](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>The minimum value being compared to `source`. |
| `max`    | [`System.Object`](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>The maximum value being compared to `source`. |

### Returns

`true` if `source` is between `min` and `max` (inclusive); otherwise, `false`.

### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception): `min` is not the same type as `source`.  
-or- `max` is not the same type as `source`.

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception): `min` is greater than `max`.

## `IsBetween(source, min, max)`

Returns a value indicating whether `source` is between `min` and `max` (inclusive).

This overload is preferred because it's more efficient: it saves on a cast when comparing `min` and `max`.

### Parameters

| Name     | Description                                                                                                                             |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `source` | [`System.IComparable`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable)<br>The source value.                             |
| `min`    | [`System.IComparable`](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable)<br>The minimum value being compared to `source`. |
| `max`    | [`System.Object`](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>The maximum value being compared to `source`.           |

### Returns

`true` if `source` is between `min` and `max` (inclusive); otherwise, `false`.

### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception): `min` is not the same type as `source`.  
-or- `max` is not the same type as `source`.

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception): `min` is greater than `max`.
