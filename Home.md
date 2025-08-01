# go‐asn1plus Wiki

[![Under Construction](https://img.shields.io/badge/warning-under%20construction-orange.svg?cacheSeconds=86400)](#)

Welcome. This section of the repository is focused on providing a clear and sensible overview of the Go `asn1plus` package (henceforth referred to as _ASN.1+_ in this document).

## About ASN.1+

The _ASN.1+_ package implements a general use ASN.1 compiler, written in pure Go by me ([Jesse Coretta](mailto:jesse.coretta@icloud.com)).

#### Highlights

 - Performant encoding/decoding
 - _Unbelievably_ flexible and accommodating type system
 - Full ASN.1 primitive implementation
 - Default value registration
 - Choice support (including support for Choice-based interfaces 🥳🎆)
 - SEQUENCE (struct) and SET (slice) support
 - Dirt simple to use, intuitive design
 - [Go pkgsite documentation](https://pkg.go.dev/github.com/JesseCoretta/go-asn1plus) contains ~100 meaningful examples, and boatloads of reference material

### Why did you do this? Are you insane?

That all depends upon who you ask.

But seriously, hear me out:

I have long since been disappointed at the ASN.1 offerings in the Go community. Its true, the `crypto` package has some underlying ASN.1 that is well-maintained, and of course we have the "`encoding/asn1`" package in the standard library.  But these are very narrow in focus, and don't really aim to implement ITU-T X.680 (et al) as a whole.  Even worse, the Go developer team has essentially disavowed ownership of the "`encoding/asn1`" package, meaning no new features will ever be added.

Branching out into the 3rd party arena was a real trip. I found a few ASN.1 packages, all of which were archived and -- again -- too narrow in focus. Some were badly designed (e.g.: excessive use of `fmt` for tasks that would have been better suited for `strconv`).

Interestingly, one package in particular ("`logicalis/asn1`") was actually on one of Google's GoDoc servers and was _somehow_ modified in a malicious manner. When the documented "main example" was copied and executed by an unsuspecting individual, the code resulted in the transmission of ones `$ENV` variables to a Russian host.  So, "`logicalis/asn1`" was out. Not sure if the author had anything to do with it, but I was still weary of continuing. More to the point, like the others, it didn't do what I needed.

> [!NOTE]
> I reported the malicious "`logicalis/asn1`" GoDoc-hosted code to Go's security team, who promptly found and eliminated it from their server.

With no avenues left to explore in Go land, I picked up every ITU-T X.Series 68N/69N document I could find and I began implementing as much as I possibly could. And then _ASN.1+_ was born.

<sup>I'm not crazy</sup>
I'm not crazy. <sub>Í̶͙͓́'̸̨̘̃̓m̶̻̓ ̸̱̂̀ͅ<sup>N̸͍̔Ó̵̳T̶̛͆ͅ</sup> ̶̜̰̍c̶̞̰͑r̸̰͇͝â̸̻͍z̷͉͂ȳ̶̺̭̌.</sub> 
<sub>I'm not crazy</sub>I AM NOT.

## Type System

The type system is one of the defining characteristics of the _ASN.1+_ package. It is designed to accommodate type aliasing and includes extensible support for "binding to" native Go types. The system also defines useful ASN.1 primitive types, including those known to be obsolete or deprecated.

### Built-in Primitives

Twenty six (26) ASN.1 primitives are implemented in this package, and are ready for immediate use. They are:

| Text               | Number          | Temporal          | Misc.              |
| :----------------- | :-------------- | :---------------- | :----------------- |
| `BMPString`        | `Enumerated`    | `Date`            | `BitString`        |
| `GeneralString`*   | `Integer`       | `DateTime`        | `Boolean`          |
| `GraphicString`*   | `Real`          | `GeneralizedTime` | `Duration`         |
| `IA5String`        |                 | `Time`            | `ObjectIdentifier` |
| `NumericString`    |                 | `TimeOfDay`       | `RelativeOID`      |
| `ObjectDescriptor` |                 | `UTCTime`*        |                    |
| `OctetString`      |                 |                   |                    |
| `PrintableString`  |                 |                   |                    |
| `T61String`*       |                 |                   |                    |
| `UniversalString`  |                 |                   |                    |
| `UTF8String`       |                 |                   |                    |
| `VideotexString`*  |                 |                   |                    |
| `VisibleString`    |                 |                   |                    |

*<sup> - deprecated/obsolete</sup>

All primitives implement the `Primitive` interface type:

```go
type Primitive interface {
        Tag() int
        String() string
        IsPrimitive() bool // always true, marker method
}
```

#### Text Primitives

In the parent section, there was mention of thirteen (13) _Text_ primitives. These all implement the `TextLike` interface:

```go
type TextLike interface{ ~string | ~[]byte }
```

In other words, all of these text-based types are based upon native Go `string` or `[]byte` instances. While they _can_ be populated manually without use of a constructor, e.g.:

```go
oct := OctetString(`testing123`)      // []byte based
prt := PrintableString(`testing456`)  // string based
```

... in certain cases -- namely those involving `UniversalString` (which uses UCS-4) and `BMPString` (which uses UTF-16) -- this may cause problems "down the road". With these types, single characters are expressed using multiple bytes in big endian.  Even if, for example, a single byte represented the ASCII letter `'a'`, the storage of this character always occupies 2 bytes for `BMPString` and 4 bytes for `UniversalString`.  

For this reason, use of the type-dedicated constructor, e.g.: `NewUniversalString`, is _always advised_. It is both _easier_ and _safer_. Use of a constructor also allows for the use of constraints, wherever needed.

#### Number Primitives

In the parent section, there was mention of three (3) _Number_ primitives. These do not implement any dedicated "numerical" interface, rather they only implement the all-encompassing `Primitive` interface.

The `Integer` type is an unbounded integer type implemented as a struct containing private instances of `int64`, `bool` and `*big.Int`. If, and ***only if***, the effective number overflows int64, the `*big.Int` value will be used.

The `Enumerated` type is based upon Go's native `int` type. It does not extend from `Integer`, however it uses the same underlying integer codec logic for efficiency reasons.

The `Real` type is an IEEE-754 compliant struct-based implementation of the ASN.1 REAL type, and contains a mantissa (`Integer`), a base (`int`) and an exponent (`int`). This type supports base values of 2, 8, 10 and 16, with base 10 being the default. This type can output instances of `float64` and `*big.Float`, and can effectively represent ASN.1 `PLUS-INFINITY` and `MINUS-INFINITY` value states.

#### Temporal Primitives

In the parent section, there was mention of six (6) _Temporal_ primitives. These all implement the `Temporal` interface:

```go
type Temporal interface {
        Cast() time.Time
        String() string
        Eq(Temporal) bool
        Ne(Temporal) bool
        Gt(Temporal) bool
        Ge(Temporal) bool
        Lt(Temporal) bool
        Le(Temporal) bool
}
```

These primitives all, ultimately, extend from Go's `time.Time` type. The underlying instance of `time.Time` can always be accessed via the `Cast` method. Equality and ordering checks can be conducted using the `Eq`, `Ne`, `Gt`, `Ge`, `Lt` and `Le` methods.

The string representation of each `Temporal` type varies. For example, `TimeOfDay.String()` will return `HH:MM:SS`, while `Date.String()` will return `YYYY-MM-DD`. The `Time` type (from which all other `Temporal` types extend directly) is a sort of catch-all and is rather inefficient. Its use is not recommended, and is intended solely for circumstances in which the particular "time format" desired is not known in advance, or is prone to change based on usage.

Note that the `Duration` type _does not_ implement the `Temporal` interface. Although admittedly "time related", `Duration` is quite different from all of the other `Temporal` types in that it only describes a duration of time, as opposed to a specific date and/or time of day.

#### Miscellaneous Primitives

TODO

### Adapters

Adapters serve to bind ASN.1 primitive types with Go native types, such as with `ObjectIdentifier` and `string`. This means that a SEQUENCE, such as:

```go
type Sequence struct {
	Field0 string
	Field1 int
}
```

... can (and will) be treated the same as:


```go
type Sequence struct {
	Field0 UTF8String
	Field1 Integer
}
```

The phrase "treated the same" means they will produce identical encodings and unmarshal (decode) in identical fashion.

Struct tags are critical for situations in which the assumed default for a type is not the desired type. In the first example, "Field0" is a string -- without tagged instructions, the compiler defers to the default "`utf8`" encoding. If, for instance, "`PrintableString`" was the desired encoding, the type definition would be rewritten as:

```go
type Sequence struct {
	Field0 string `asn1:"printable"`
	Field1 int
}
```

The encoder sees the string encoding flag "`printable`" and defers to the mechanics implemented for the `PrintableString` type.

Using adapters is an ideal option for users who wish "to keep it simple" but do not need to extend any custom types with methods.

A few dozen combinations of native Go types and _ASN.1+_ primitives have been registered as "prefabs" within the _ASN.1+_ package. Users wanting unusual or non-standard registrations (e.g.: `[]rune`) may register such configurations at their own discretion using the `RegisterAdapter` generic function.

At the time of this writing, the following represents the complete adapter registration collection:

|   ⓘ  | ASN.1 Type         | Go Type         | Keywords (struct or Options tags)                 |
| :---- | :----------------- | :-------------- | :------------------------------------------------ |
| 🟥    | `Integer`          | `int`           | `int\|integer`                                    |
| 🟥    | `Integer`          | `*big.Int`      | `int\|integer`                                    |
|       | `Enumerated`       | `int`           | `enum\|enumerated`                                |
|       | `Real`             | `float64`       | `real2`                                           |
|       | `Real`             | `float64`       | `real8`                                           |
| 🟥    | `Real`             | `float64`       | `real\|real10`                                    |
|       | `Real`             | `float64`       | `real16`                                          |
|       | `Real`             | `*big.Float`    | `real2`                                           |
|       | `Real`             | `*big.Float`    | `real8`                                           |
| 🟥    | `Real`             | `*big.Float`    | `real\|real10`                                    |
|       | `Real`             | `*big.Float`    | `real16`                                          |
|       | `ObjectIdentifier` | `string`        | `oid\|objectidentifier\|object-identifier`        |
|       | `RelativeOID`      | `string`        | `reloid\|relativeoid\|relative-oid`               |
|       | `ObjectDescriptor` | `string`        | `descriptor\|objectdescriptor\|object-descriptor` |
| 🟥    | `Boolean`          | `bool`          | `bool\|boolean`                                   |
|       | `GeneralizedTime`  | `time.Time`     | `gt\|generalizedtime\|generalized-time`           |
|       | `GeneralizedTime`  | `string`        | `gt\|generalizedtime\|generalized-time`           |
| 🟨    | `UTCTime`          | `time.Time`     | `utc\|utctime\|utc-time`                          |
| 🟨    | `UTCTime`          | `string`        | `utc\|utctime\|utc-time`                          |
|       | `Date`             | `time.Time`     | `date`                                            |
|       | `Date`             | `string`        | `date`                                            |
|       | `DateTime`         | `time.Time`     | `datetime\|date-time`                             |
|       | `DateTime`         | `string`        | `datetime\|date-time`                             |
|       | `TimeOfDay`        | `time.Time`     | `timeofday\|time-of-day`                          |
|       | `TimeOfDay`        | `string`        | `timeofday\|time-of-day`                          |
|       | `Time`             | `time.Time`     | `time`                                            |
|       | `Time`             | `string`        | `time`                                            |
|       | `Duration`         | `string`        | `duration`                                        |
| 🟥    | `Duration`         | `time.Duration` | `duration`                                        |
|       | `Duration`         | `int64`         | `duration`                                        |
| 🟥    | `UTF8String`       | `string`        | `utf8\|utf8string`                                |
|       | `NumericString`    | `string`        | `numeric\|numericstring`                          |
|       | `PrintableString`  | `string`        | `printable\|printablestring`                      |
|       | `Visible`          | `string`        | `visible\|visiblestring`                          |
|       | `OctetString`      | `string`        | `octet\|octetstring`                              |
|       | `OctetString`      | `[]byte`        | `octet\|octetstring`                              |
|       | `IA5String`        | `string`        | `ia5\|ia5string`                                  |
|       | `BMPString`        | `string`        | `bmp\|bmpstring`                                  |
|       | `UniversalString`  | `string`        | `universal\|universalstring`                      |
|       | `BitString`        | `[]byte`        | `bit\|bitstring`                                  |
| 🟨    | `GraphicString`    | `string`        | `graphic\|graphicstring`                          |
| 🟨    | `GeneralString`    | `string`        | `general\|generalstring`                          |
| 🟨    | `VideotexString`   | `string`        | `videotex\|videotexstring`                        |
| 🟨    | `T61String`        | `string`        | `t61\|teletex\|t61string\|teletexstring`          |

|  ⓘ  | Meaning                        |
| :--: | :----------------------------- |
| 🟥   | Go Type Adapter default        | 
| 🟨   | ASN.1 Type deprecated          |

An adapter's default (🟥) is defined by its Go type -- _not_ its ASN.1 primitive. This means that if more than one ASN.1 primitive supports the Go `int` type (such as the case with `Integer` and `Enumerated`), only ***one*** of those primitives can claim "default" status.

Keeping with that example, and given that `Integer` claims said default `int` status, in cases where `Enumerated` is being expressed as an `int` it is necessary to declare the `enum` tag/keyword. This can happen in two different ways.

First, by struct tags if the `Enumerated` value is to be written to an `int` field:

```go
type MySequence struct {
      FieldX int `asn1:"enum"`
}
```

And second, for situations where the `Enumerated` is a top-level value (i.e.: not a field value), use `Options.Identifier`:

```go
opts := &Options{Identifier:"enum"} // with or without &, doesn't matter
var e int = 3
pkt, err := Marshal(e, With(opts))
...
```

In either case, it is also necessary for this information to be made available to the `Unmarshal` branch.

To see the current state of the underlying adapter registry, one can iterate a call to `ListAdapters`:

```go
for idx, adapter := range ListAdapters() {
        fmt.Printf("Adapter %d:\n", idx)
        if adapter.Keyword == "" {
                fmt.Printf("\tGo Type:%s -- DEFAULT --\n", adapter.GoType)
        } else {
                fmt.Printf("\tGo Type:%s\n", adapter.GoType)
                fmt.Printf("\tKeyword:%s\n", adapter.Keyword)
        }
        fmt.Printf("\tPrimitive:%s\n", adapter.Primitive)
}

// Output:

Adapter 0:
	Go Type:string
	Keyword:octet
	Primitive:asn1plus.textCodec[github.com/JesseCoretta/go-asn1plus.OctetString]
Adapter 1:
	Go Type:string
	Keyword:ia5
	Primitive:asn1plus.textCodec[github.com/JesseCoretta/go-asn1plus.IA5String]

// ... omitted for brevity

Adapter 85:
	Go Type:time.Duration -- DEFAULT --
	Primitive:asn1plus.durationCodec[github.com/JesseCoretta/go-asn1plus.Duration]
Adapter 86:
	Go Type:bool -- DEFAULT --
	Primitive:asn1plus.booleanCodec[github.com/JesseCoretta/go-asn1plus.Boolean]
Adapter 87:
	Go Type:string -- DEFAULT --
	Primitive:asn1plus.textCodec[github.com/JesseCoretta/go-asn1plus.UTF8String]
```

Inclusion of the package-defined "prefabs" can be skipped completely via the `go` executable using the `-tags asn1_no_adapter_pf` build tag statement at build/run time.

### Type Definition

Sometimes, it may be desirable to create your own type based on one of the provided ASN.1 primitives, e.g.:

```go
type MyString UTF8String
```

Naturally `MyString` can be extended with methods as needed, and will be visible during type assertion. The only downside is that one must re-implement (wrap) all of the methods which the original base type extended.

The alias registration system in _ASN.1+_ stores every registered `Primitive` type -- along with optional components such as custom codecs and constraints -- in an underlying index. This index is consulted during codec operations, allowing use of this custom type no differently than with the package-included types.

Keeping with the above example, registration is as easy as:

```go
RegisterTextAlias[MyString](
   tag, // likely TagUTF8String (12)
   0,   // User opted for NO codec constraint runs
   nil, // DecodeVerifier closure (custom decoder verifier, nil performs no special handling)
   nil, // DecodeOverride closure (custom decoder, nil uses pkg default)
   nil) // EncodeOverride closure (custom encoder, nil uses pkg default)
```

The "tag" input variable is an `int` which represents the ASN.1 type tag (for example, 12 for `UTF8String`). When used, the newly registered type will bear that tag during all codec operations.

## Constraints System

_ASN.1+_ implements a powerful constraints system, allowing the constraining of values in a wide variety of contexts. The system is extensible and largely closure-based, allowing limitless control by the user in terms of locking down the acceptance of values to extremely narrow qualifications.

Each type constructor in the _ASN.1+_ package -- for example `NewOctetString` -- allows the inclusion of constraint functions which match the signature:

```go
type Constraint[T any] func(T) error
```

For example:

```go
var octetStringConstraint Constraint[OctetString] = func(o OctetString) (err error) {
	for i := 0; i < len([]rune(string(o))); i++ {
		// ... your code here ... //
		// error on bad unicode characters, etc...
	}

	return
}

oct, err := NewOctetString(myValue, octetStringConstraint, ... others if needed ...)
...
```

Constraints can also be used in an ad-hoc manner. For instance:

```go
// Define lower and upper bounds for the size constraint.
lower, _ := NewInteger(1)
upper, _ := NewInteger(3)

// Create a SizeConstraint for types that implement Lengthy.
constraint := SizeConstraint[exampleSeqOf](lower, upper)

// Define two sequences using the unexported type "sequence".
validSeq := exampleSeqOf{"a", "b"}             // length 2 -- PASS
invalidSeq := exampleSeqOf{"a", "b", "c", "d"} // length 4 -- FAIL

// Test the valid sequence.
if err := constraint(validSeq); err != nil {
        fmt.Println(err)
} else {
        fmt.Println("validSeq OK")
}

// Test the invalid sequence.
if err := constraint(invalidSeq); err != nil {
        fmt.Println(err)
} else {
        fmt.Println("invalidSeq OK")
}

// Output:
// validSeq OK
// CONSTRAINT VIOLATION: size 4 is out of bounds [1, 3]
```

Constraints can also be used during type alias registration, and will result in automatic execution during subsequent codec operations. Consider the built-in `UniversalString` registration (see the bottom of `us.go`):

```go
RegisterTextAlias[UniversalString](TagUniversalString,
        UniversalStringConstraintPhase, // constrain during decoding only
        universalStringDecoderVerify,   // unrelated
        decodeUniversalString,          // unrelated
        encodeUniversalString,          // unrelated
        UniversalSpec)                  // specification constraint
```

`UniversalSpec`, and any subsequent constraints that might have otherwise been supplied, will be executed during the decoding phase only.

### Tagged Constraints

Constraints can even be referenced, whether individually or as a group, via the `constraint` struct tag. Consider the following Constraints:

```go
        // Prohibit use of any digit characters
        digitConstraint := func(x any) (err error) {
                o, _ := x.(UniversalString)
                for i := 0; i < len(o); i++ {
                        if '0' <= rune(o[i]) && rune(o[i]) <= '9' {
                                err = fmt.Errorf("Constraint violation: policy prohibits digits")
                                break
                        }
                }
                return
        }

        // Prohibit any lower-case ASCII letters
        caseConstraint := func(x any) (err error) {
                o, _ := x.(UniversalString)
                for i := 0; i < len(o); i++ {
                        if 'a' <= rune(o[i]) && rune(o[i]) <= 'z' {
                                err = fmt.Errorf("Constraint violation: policy prohibits lower-case ASCII")
                                break
                        }
                }
                return
        }
```

What one can do is register the above constraints in a single group. Here, we call it "`octetStringConstraints`":

```go
RegisterTaggedConstraintGroup("octetStringConstraints", ConstraintGroup{
        digitConstraint,
        caseConstraint,
})
```

Now we can define our SEQUENCE which utilizes the Constraint:

```go
type MySequence struct {
        Name  PrintableString
        Badge OctetString `asn1:"constraint:octetStringConstraints"`
}
```

Subsequent codec operations involving this type will constrain the "Badge" field value to the specifications set forth by the `digitConstraint` and `caseConstraint` closures (and in that order).

### Constraint Phasing

Constraints can be limited to only a particular phase of the encoding process. The _ASN.1+_ package defines this practice as "_constraint phasing_". This concept has no bearing on _constructor_ constraints (e.g.: use of one or more constraints with the `NewUTF8String` function), and **only** pertains to the ASN.1 encoding/decoding processes.

Constraint phasing can be useful depending on the nature of trust between two parties in terms of payload validity.  In cases where a particular receiver does not have faith that a sender will send legal data, it may be desirable to employ decoding phase constraints. Conversely, a receiver may have full confidence in the quality of packets dispatched from a sender and, for purely performance reasons, may skip constraints altogether.

The built-in types, such as `UTF8String`, `Real` and `ObjectIdentifier` only execute codec-driven constraints for the decoding (read) half of the journey. Users may wish to execute constraints during encoding operations only, which is possible using any one of the global "Constraint Phase" variables.

For example, for `UTF8String`, set the appropriate phase variable before runtime begins.

```go
UTF8StringConstraintPhase = CodecConstraintEncoding
//... your Marshal calls ensue ...
```

> [!NOTE]
> Changing a global constraint phase variable, such as `UTF8StringConstraintPhase`, _after_ registration will have no effect.

In doing the above, the _decoding_ process shall not execute (potentially costly) constraints.

This behavior is also achievable for SEQUENCE fields in an ad-hoc manner. Consider the following redesign of the above `MySequence` definition:

```go
type MySequence struct {
        Name  PrintableString
        Badge OctetString `asn1:"constraint:^octetStringConstraints"`
}
```

The circumflex accent (`^`) tells the codec layer to only execute the named constraint during the beginning (encoding) phase. Replace `^` with `$` for the opposite effect. Using neither of these flag characters will result in constraints being applied during both phases. This may or may not be desirable, depending on the scenario.

## Codec Operations

Encoding and decoding of data in _ASN.1+_ is easy.

```go
pdu, err := Marshal(someVar, With(DER)) // Distinguished Encoding Rules
...

var dest whateverType
err = Unmarshal(pdu, &dest)
...
```

### Options

In certain cases, it may be desirable to encode a value under certain specifications. For example, often it is necessary to use the `APPLICATION` ASN.1 class instead of the default `UNIVERSAL`. To do this for a top-level object, use the `*Options` type:

```go
opts := &Options{}
opts.SetClass(ClassApplication)

pdu, err := Marshal(someVar, With(DER, opts)) // Distinguished Encoding Rules w/ options
...

var dest whateverType
err = Unmarshal(pdu, &dest, opts)
...
```

For cases where a value is a field in a SEQUENCE, struct tags can accomplish much the same thing:

```go
type MySequence struct {
     FieldX OctetString `asn1:"application"`
}
```

For complex cases, typically involving large "nested" structures in which the use of struct tags may not be possible, it may be desirable to pre-register fixed options so that the codec subsystem will automatically invoke the correct settings based on type alone.  Generally it is best to register such defaults within an `init() { ... }` instance.

```go
func init() {
        o := &Options{...desired settings...}
        RegisterOverrideOptions(MyCustomType{}, o)
}

// ... elsewhere in your code ...

my := MyCustomType{...values...}
pkt, err := Marshal(my) // options will be looked-up in registry per type
```

As of the time of this writing, the following struct tags can be used for various codec operations. In most cases, the tags equate to a specific field within `Options` that may be modified.

|  Parameter      | Syntax                                       | Notes                                                              |
| :-------------- | :------------------------------------------- | :----------------------------------------------------------------- |
| `class`         | no parameter, value only                     | `application\|context-specific\|private`                           |
| `tag`           | `tag:` + any unsigned integer                | Unless class is overridden, `CONTEXT SPECIFIC` is imposed          |
| `explicit`      | parameter only, no value                     | Whether `tag:` is used to wrap value                               |
| `optional`      | parameter only, no value                     | Whether an error relating to an empty value is ignored             |
| `default`       | `default:[:]` + int, bool, string or keyword | `::<keyword>` relates to a `RegisterDefaultValue` entry            |
| `components-of` | parameter only, no value                     | ASN.1 sequence embedding; anonymous field required                 |
| `choices`       | `choices:` + registered choices keyword      | See `RegisterChoices`                                              |
| `...`           | parameter only, no value                     | Extensions preserved as `TLV` slices (`[]TLV`)                     |
| `absent`        | parameter only, no value                     | Whether the field value must be nil; pointer types only            |
| `automatic`     | parameter only, no value                     | Whether to impose automatic tagging                                |
| `set\|sequence` | parameter only, no value                     | Treat the value as a `SET` or `SEQUENCE` respectively              |
| `indefinite`    | parameter only, no value                     | Value is known to be of an `INDEFINITE` length                     |
| `constraints`   | `constraints:` + `[]string{...}`             | Zero or more `RegisterTaggedConstraint[Group]` entries             |
| `identifier`    | no parameter, value only                     | See [Adapters](#Adapters) for complete list of valid identifiers   |

### Packet Analysis

Following the encoding process -- and ostensibly prior to decoding -- users may examine the hexadecimal ASN.1 bytes found within the `PDU`:

```go
fmt.Printf("%s Packet hex: %s\n", pdu.Type(), pdu.Hex())
DER Packet hex: 0A 08 AB1BC7163FAE8810BD0EFEE01
```

For a more in-depth look, one may prepare an `io.Writer`, feed the pointer to a call of `pdu.Dump`, then read the `io.Writer`:

```go
var bld strings.Builder // or bytes.Buffer, et al...
pdu.Dump(&bld)
fmt.Printf("%s\n", bld.String())
```

## Choice

The _ASN.1+_ package offers a slick ASN.1 CHOICE implementation that is easy to use.

First, there is a basic interface wrapper type known simply as `Choice` which encapsulates an `any`.

```go
type Choice interface {
	Value() any // access the actual value
        Tag() int   // access the choice context tag (-1 if unused)
}
```

Instances of this type can be created using the `NewChoices` package-level function. An optional context specific tag, e.g.: `[3]`, can be passed as an integer when the set of `Choices` in question contains more than one alternative of a single type (which would otherwise result in ambiguous selection issues).

```go
ch := NewChoice(OctetString("hello")) // no context tagging
ch := NewChoice(OctetString("hello"), 3) // context tag [3]
```

The `Choice` type is intended to be present anywhere an ASN.1 CHOICE is to be made. For example, as a SEQUENCE (struct) field:

```go
type MySequence struct {
	Field0 OctetString
	Field1 Choice `asn1:"choices:myChoices"`
}
```

The `choices:myChoices` struct tag parameter indicates the name of the `Choices` instance to read. This is where the `Choices` (plural) type comes into play.

In most languages, a value of ASN.1 CHOICE merely holds the chosen alternative. Normally the list of available choices -- or, alternatives -- are a separate object that must be referenced. This is the case with _ASN.1+_ as well. The `Choices` type serves as a purpose-specific list of ASN.1 CHOICE alternatives -- that is, a list of allowed type/tag combinations from which a selection may be made.

Consider the above `MySequence` example. "Field1" expects a `Choice`, and that `Choice` must honor the possible alternatives described within the "myChoices" `Choices` instance.

To create that `Choices` instance, one uses the `Choices.Register` method likely within an `init()` definition:

```go
ch := NewChoices()
// A simple Choices instance with no duplicate types
ch.Register(nil, Real{})
ch.Register(nil, ObjectIdentifier{})
ch.Register(nil, Integer{})
ch.Register(nil, Null{})

// Don't forget to register the choices globally
RegisterChoices("myChoices", ch) // case is not significant
```

After this point, it is not necessary to keep the original `Choices` instance. It can be retrieved via the `GetChoices` package-level function if needed. `Choices` may also be unregistered using the `UnregisterChoices` package-level function.

Given the above `MySequence` example, lets assume an `ObjectIdentifier` was selected:

```go
// Transmitter code

oid, _ := NewObjectIdentifier(1,3,6,1,4,1,56521)
my := MySequence{OctetString("hello"), NewChoice(oid)}
pdu, err := Marshal(my, With(BER))
if err != nil { panic(err) }

// Receiver code (this requires the receiver
// knows about the available choices)

var dest MySequence
err := Unmarshal(pdu)
if err != nil { panic(err) }
```

The receiver instance of `MySequence` should contain the same values as those that were originally sent by the transmitter.

But how will this work in cases where, for example, more than one choice alternative is the same type? For example, `EmbeddedPDV`:

```asn1
EmbeddedPDV ::= [UNIVERSAL 11] IMPLICIT SEQUENCE {
identification CHOICE {
    syntaxes SEQUENCE {
        abstract OBJECT IDENTIFIER,
            transfer OBJECT IDENTIFIER }
            syntax OBJECT IDENTIFIER		-- OID
            presentation-context-id INTEGER
            context-negotiation SEQUENCE {
                presentation-context-id INTEGER,
                transfer-syntax OBJECT IDENTIFIER }
            transfer-syntax OBJECT IDENTIFIER	-- another OID
            fixed NULL
},
```

Its quite simple -- they should be context tagged during registration:

```go
ch := NewChoices()
o := &Options{}
ch.Register(nil, Syntaxes{}, 		o.SetTag(0))
ch.Register(nil, ObjectIdentifier{},    o.SetTag(1))
ch.Register(nil, Integer{}, 		o.SetTag(2))
ch.Register(nil, ContextNegotiation{},	o.SetTag(3))
ch.Register(nil, ObjectIdentifier{}, 	o.SetTag(4))
ch.Register(nil, Null{}, 		o.SetTag(5))

// Don't forget to register the choices globally
RegisterChoices("identification", ch)
```

And, as you might expect, the `EmbeddedPDV` definition includes the list of choice alternatives:

```go
type EmbeddedPDV struct {
        Identification      Choice           `asn1:"choices:identification"`
        DataValueDescriptor ObjectDescriptor `asn1:"optional"`
        DataValue           OctetString
}
```

But what if the `Choice` is an interface? Consider an implementation of RFC4515 (LDAP Search Filters):

```go
type Filter interface {
	// ... common methods ...
}

type FilterAnd []Filter
type FilterOr []Filter
type FilterNot struct { Filter }
type FilterAVA struct {
        Desc  AttributeDescription
        Value AssertionValue
}

type FilterEqualityMatch FilterAVA
type FilterGreaterOrEqual FilterAVA
type FilterLessOrEqual FilterAVA
type FilterApproximate FilterAVA

type FilterPresent struct {
	Desc AttributeDescription
}

type MatchingRuleAssertion struct {
        MatchingRule MatchingRuleID       `asn1:"tag:1,optional"`
        Type         AttributeDescription `asn1:"tag:2,optional"`
        MatchValue   AssertionValue       `asn1:"tag:3"`
        DNAttributes Boolean              `asn1:"tag:4,default:false"`
}
type FilterExtensibleMatch MatchingRuleAssertion
type FilterSubstrings struct {
        Type       AttributeDescription
        Substrings SubstringAssertion
}
```

Normally, use of an interface would result in a codec error, given that the package likely has no idea what instances _implement_ the interface.

To solve this problem, we utilize the `Choices.Register` method again, but this type we fill in the first parameter with something other than a bare nil.

```go
ch := NewChoices()
o := &Options{}

ch.Register((*Filter)(nil), FilterAnd{},             o.SetTag(0))
ch.Register((*Filter)(nil), FilterOr{},              o.SetTag(1))
ch.Register((*Filter)(nil), FilterNot{},             o.SetTag(2))
ch.Register((*Filter)(nil), FilterEqualityMatch{},   o.SetTag(3))
ch.Register((*Filter)(nil), FilterSubstrings{},      o.SetTag(4))
ch.Register((*Filter)(nil), FilterGreaterThan{},     o.SetTag(5))
ch.Register((*Filter)(nil), FilterLessThan{},        o.SetTag(6))
ch.Register((*Filter)(nil), FilterPresent{},         o.SetTag(7))
ch.Register((*Filter)(nil), FilterApproximate{},     o.SetTag(8))
ch.Register((*Filter)(nil), FilterExtensibleMatch{}, o.SetTag(9))
```

## Value Defaults

The `encoding/asn1` package only allows the most basic defaults, such as BOOLEAN or INTEGER. _ASN.1+_, on the otherhand, supports any default desired, even something constructed like a SEQUENCE.

Similar to the ASN.1 CHOICE system in _ASN.1+_, the defaults system is a central name/type associative registry. It is extremely easy to use:

```go
def := PrintableString("this is the default")
RegisterDefaultValue("myPS", def)

type MySequence struct {
        Field1 OctetString
        // IMPORTANT: The DOUBLE COLON (::) causes the registry lookup
        // rather than the value being taken literally.
        Field2 PrintableString `asn1:"default::myPS"`
}

oct := OctetString("test")
my := MySequence{oct, def}

pdu, err := Marshal(my)
if err != nil { panic(err) }

fmt.Println(pdu.Hex())

// Output: 30 06 040474657374
```

Nice and short. The encoder realized that the value present was identical to the default value, therefore it was not encoded and will not consume valuable bandwidth during transmission.

Now let's repeat, but this time with a non-default value.

```go
my.Field2 = PrintableString("not a default")
pdu, err := Marshal(my)
if err != nil { panic(err) }

fmt.Println(pdu.Hex())

// Output: 30 15 040474657374130D6E6F7420612064656661756C74
```
Significantly larger, proving that the non-default value was recognized as such and encoded normally.

When decoded, the default value will be placed in the destination instance as if it were present in the wire bytes originally.

The _ASN.1+_ package will panic if a registered default value is not writable to the destination (e.g.: when trying to write an `Integer` directly to `int`).

## Package notes

This section contains non-ASN.1 related package notes, such as benchmark commands.

### Performance

This section contains various benchmark and utilization commands.

#### Package Benchmarks With Allocation Counts

```
$ go test -run=^$ -bench=. -benchmem ./...

goos: linux
goarch: amd64
pkg: github.com/JesseCoretta/go-asn1plus
cpu: 11th Gen Intel(R) Core(TM) i5-1155G7 @ 2.50GHz
BenchmarkEncodeDirectoryString-8   	 1269742	       903.4 ns/op	     248 B/op	      14 allocs/op
BenchmarkDecodeDirectoryString-8   	 1000000	      1093 ns/op	     488 B/op	      23 allocs/op
BenchmarkVideotexConstructor-8     	25877163	        39.20 ns/op	       0 B/op	       0 allocs/op
```

#### CPU/Heap Profiles During Benchmarks

```
$ go test -run=^$ -bench=. -cpuprofile=cpu.out -memprofile=mem.out ./...

goos: linux
goarch: amd64
pkg: github.com/JesseCoretta/go-asn1plus
cpu: 11th Gen Intel(R) Core(TM) i5-1155G7 @ 2.50GHz
BenchmarkEncodeDirectoryString-8   	 1000000	      1045 ns/op
BenchmarkDecodeDirectoryString-8   	 1000000	      1202 ns/op
BenchmarkVideotexConstructor-8     	27253896	        44.13 ns/op
PASS
ok  	github.com/JesseCoretta/go-asn1plus	3.713s
```

#### Top CPU Consumers

```
$ go tool pprof -top cpu.out

File: go-asn1plus.test
Type: cpu
Time: Jun 16, 2025 at 8:35pm (PDT)
Duration: 3.71s, Total samples = 3.58s (96.55%)
Showing nodes accounting for 3.29s, 91.90% of 3.58s total
Dropped 64 nodes (cum <= 0.02s)
      flat  flat%   sum%        cum   cum%
     0.42s 11.73% 11.73%      0.65s 18.16%  runtime.stringtoslicerune
     0.31s  8.66% 20.39%      0.31s  8.66%  github.com/JesseCoretta/go-asn1plus.isVideotex (inline)
     0.29s  8.10% 28.49%      0.59s 16.48%  runtime.mallocgc
     0.22s  6.15% 34.64%      1.18s 32.96%  github.com/JesseCoretta/go-asn1plus.NewVideotexString
     0.20s  5.59% 40.22%      0.20s  5.59%  runtime.decoderune
     0.11s  3.07% 43.30%      0.11s  3.07%  internal/abi.Name.ReadVarint (inline)
     0.11s  3.07% 46.37%      0.42s 11.73%  runtime.growslice
     0.11s  3.07% 49.44%      0.11s  3.07%  runtime.nextFreeFast (inline)
     0.08s  2.23% 51.68%      0.08s  2.23%  runtime.duffcopy
     0.08s  2.23% 53.91%      0.08s  2.23%  runtime.resolveNameOff
     0.08s  2.23% 56.15%      0.08s  2.23%  sync.(*poolChain).popTail
     0.07s  1.96% 58.10%      0.07s  1.96%  runtime.(*mspan).writeHeapBitsSmall
     0.06s  1.68% 59.78%      1.24s 34.64%  github.com/JesseCoretta/go-asn1plus.BenchmarkVideotexConstructor
     0.05s  1.40% 61.17%      0.28s  7.82%  github.com/JesseCoretta/go-asn1plus.EncodingRule.New
     0.05s  1.40% 62.57%      0.53s 14.80%  github.com/JesseCoretta/go-asn1plus.mkerrf
     0.05s  1.40% 63.97%      0.37s 10.34%  reflect.implements
     0.05s  1.40% 65.36%      0.13s  3.63%  reflect.resolveNameOff
     0.05s  1.40% 66.76%      0.05s  1.40%  runtime.memmove
     0.05s  1.40% 68.16%      0.05s  1.40%  runtime.roundupsize (inline)
     0.04s  1.12% 69.27%      0.46s 12.85%  github.com/JesseCoretta/go-asn1plus.isPrimitive
     0.04s  1.12% 70.39%      0.04s  1.12%  runtime.duffzero
     0.04s  1.12% 71.51%      0.04s  1.12%  runtime.mapaccess2_faststr
     0.04s  1.12% 72.63%      0.05s  1.40%  runtime.resolveTypeOff
     0.03s  0.84% 73.46%      0.05s  1.40%  github.com/JesseCoretta/go-asn1plus.(*DERPacket).Append
     0.03s  0.84% 74.30%      0.03s  0.84%  github.com/JesseCoretta/go-asn1plus.setPacketOffset
     0.03s  0.84% 75.14%      0.14s  3.91%  internal/abi.Name.Name
     0.03s  0.84% 75.98%      0.40s 11.17%  reflect.(*rtype).Implements
     0.03s  0.84% 76.82%      0.03s  0.84%  reflect.typedmemmove
     0.03s  0.84% 77.65%      0.03s  0.84%  runtime.deductAssistCredit
     0.03s  0.84% 78.49%      0.03s  0.84%  runtime.memclrNoHeapPointers
     0.03s  0.84% 79.33%      0.12s  3.35%  sync.(*Pool).getSlow
     0.02s  0.56% 79.89%      0.10s  2.79%  github.com/JesseCoretta/go-asn1plus.EncodingRule.newTLV (inline)
     0.02s  0.56% 80.45%      0.79s 22.07%  github.com/JesseCoretta/go-asn1plus.unmarshalSequence
     0.02s  0.56% 81.01%      0.07s  1.96%  reflect.resolveTypeOff
     0.02s  0.56% 81.56%      0.02s  0.56%  runtime.(*mspan).init
     0.02s  0.56% 82.12%      0.02s  0.56%  runtime.futex
     0.02s  0.56% 82.68%      0.09s  2.51%  runtime.mapaccess2
     0.02s  0.56% 83.24%      0.29s  8.10%  runtime.newobject
     0.02s  0.56% 83.80%      0.03s  0.84%  runtime.strequal
     0.02s  0.56% 84.36%      0.04s  1.12%  runtime.typehash
     0.02s  0.56% 84.92%      0.36s 10.06%  strings.(*Builder).WriteString (inline)
     0.02s  0.56% 85.47%      0.12s  3.35%  sync.(*Map).Load
     0.02s  0.56% 86.03%      0.02s  0.56%  sync.(*poolChain).popHead
     0.01s  0.28% 86.31%      0.04s  1.12%  github.com/JesseCoretta/go-asn1plus.(*DERPacket).SetOffset
     0.01s  0.28% 86.59%      0.11s  3.07%  github.com/JesseCoretta/go-asn1plus.(*DERPacket).TLV
     0.01s  0.28% 86.87%      1.22s 34.08%  github.com/JesseCoretta/go-asn1plus.BenchmarkDecodeDirectoryString
     0.01s  0.28% 87.15%      0.02s  0.56%  github.com/JesseCoretta/go-asn1plus.effectiveTag
     0.01s  0.28% 87.43%      0.13s  3.63%  github.com/JesseCoretta/go-asn1plus.encodeTLV
     0.01s  0.28% 87.71%      0.10s  2.79%  github.com/JesseCoretta/go-asn1plus.getTLV
     0.01s  0.28% 87.99%      0.75s 20.95%  github.com/JesseCoretta/go-asn1plus.marshalPrimitive
     0.01s  0.28% 88.27%      1.14s 31.84%  github.com/JesseCoretta/go-asn1plus.unmarshalValue
     0.01s  0.28% 88.55%      0.20s  5.59%  github.com/JesseCoretta/go-asn1plus.writeTLV
     0.01s  0.28% 88.83%      0.04s  1.12%  reflect.(*interfaceType).nameOff (inline)
     0.01s  0.28% 89.11%      0.04s  1.12%  reflect.(*interfaceType).typeOff (inline)
     0.01s  0.28% 89.39%      0.05s  1.40%  reflect.(*rtype).String
     0.01s  0.28% 89.66%      0.07s  1.96%  reflect.Value.Interface (inline)
     0.01s  0.28% 89.94%      0.06s  1.68%  reflect.packEface
     0.01s  0.28% 90.22%      0.07s  1.96%  runtime.(*mcache).nextFree
     0.01s  0.28% 90.50%      0.04s  1.12%  runtime.(*mcentral).cacheSpan
     0.01s  0.28% 90.78%      0.02s  0.56%  runtime.(*spanSet).push
     0.01s  0.28% 91.06%      0.08s  2.23%  runtime.heapSetType
     0.01s  0.28% 91.34%      0.02s  0.56%  runtime.scanobject
     0.01s  0.28% 91.62%      0.27s  7.54%  sync.(*Pool).Get
     0.01s  0.28% 91.90%      0.02s  0.56%  sync.(*Pool).pin
         0     0% 91.90%      1.03s 28.77%  github.com/JesseCoretta/go-asn1plus.BenchmarkEncodeDirectoryString
         0     0% 91.90%         1s 27.93%  github.com/JesseCoretta/go-asn1plus.Marshal
         0     0% 91.90%      0.32s  8.94%  github.com/JesseCoretta/go-asn1plus.PrintableString.write
         0     0% 91.90%      1.21s 33.80%  github.com/JesseCoretta/go-asn1plus.Unmarshal
         0     0% 91.90%      0.47s 13.13%  github.com/JesseCoretta/go-asn1plus.adapterForValue
         0     0% 91.90%      0.07s  1.96%  github.com/JesseCoretta/go-asn1plus.getBuf (inline)
         0     0% 91.90%      0.08s  2.23%  github.com/JesseCoretta/go-asn1plus.implicitOptions (inline)
         0     0% 91.90%      0.06s  1.68%  github.com/JesseCoretta/go-asn1plus.init.func3
         0     0% 91.90%      0.04s  1.12%  github.com/JesseCoretta/go-asn1plus.init.func6
         0     0% 91.90%      0.42s 11.73%  github.com/JesseCoretta/go-asn1plus.lookupAdapter
         0     0% 91.90%      0.87s 24.30%  github.com/JesseCoretta/go-asn1plus.marshalValue
         0     0% 91.90%      0.09s  2.51%  github.com/JesseCoretta/go-asn1plus.marshalViaAdapter
         0     0% 91.90%      0.02s  0.56%  github.com/JesseCoretta/go-asn1plus.toPtr
         0     0% 91.90%      0.02s  0.56%  reflect.(*rtype).Field
         0     0% 91.90%      0.13s  3.63%  reflect.(*rtype).nameOff (inline)
         0     0% 91.90%      0.07s  1.96%  reflect.(*rtype).typeOff (inline)
         0     0% 91.90%      0.06s  1.68%  reflect.nameOffFor (inline)
         0     0% 91.90%      0.03s  0.84%  reflect.typeOffFor (inline)
         0     0% 91.90%      0.04s  1.12%  reflect.unsafe_New
         0     0% 91.90%      0.06s  1.68%  reflect.valueInterface
         0     0% 91.90%      0.05s  1.40%  runtime.(*mcache).refill
         0     0% 91.90%      0.03s  0.84%  runtime.(*mcentral).grow
         0     0% 91.90%      0.02s  0.56%  runtime.(*mcentral).uncacheSpan
         0     0% 91.90%      0.03s  0.84%  runtime.(*mheap).alloc
         0     0% 91.90%      0.03s  0.84%  runtime.(*mheap).alloc.func1
         0     0% 91.90%      0.03s  0.84%  runtime.(*mheap).allocSpan
         0     0% 91.90%      0.02s  0.56%  runtime.(*mheap).initSpan
         0     0% 91.90%      0.02s  0.56%  runtime.(*sweepLocked).sweep
         0     0% 91.90%      0.02s  0.56%  runtime.bgsweep
         0     0% 91.90%      0.03s  0.84%  runtime.convT
         0     0% 91.90%      0.03s  0.84%  runtime.efaceeq
         0     0% 91.90%      0.02s  0.56%  runtime.findRunnable
         0     0% 91.90%      0.02s  0.56%  runtime.futexsleep
         0     0% 91.90%      0.04s  1.12%  runtime.gcBgMarkWorker
         0     0% 91.90%      0.03s  0.84%  runtime.gcBgMarkWorker.func2
         0     0% 91.90%      0.03s  0.84%  runtime.gcDrain
         0     0% 91.90%      0.03s  0.84%  runtime.gcDrainMarkWorkerDedicated (inline)
         0     0% 91.90%      0.02s  0.56%  runtime.mPark (inline)
         0     0% 91.90%      0.03s  0.84%  runtime.makeslice
         0     0% 91.90%      0.02s  0.56%  runtime.mcall
         0     0% 91.90%      0.03s  0.84%  runtime.nilinterequal
         0     0% 91.90%      0.04s  1.12%  runtime.nilinterhash
         0     0% 91.90%      0.02s  0.56%  runtime.notesleep
         0     0% 91.90%      0.02s  0.56%  runtime.park_m
         0     0% 91.90%      0.05s  1.40%  runtime.rtype.typeOff (inline)
         0     0% 91.90%      0.02s  0.56%  runtime.schedule
         0     0% 91.90%      0.02s  0.56%  runtime.stopm
         0     0% 91.90%      0.02s  0.56%  runtime.sweepone
         0     0% 91.90%      0.09s  2.51%  runtime.systemstack
         0     0% 91.90%      3.49s 97.49%  testing.(*B).launch
         0     0% 91.90%      3.49s 97.49%  testing.(*B).runN
```

#### Top Allocation Sites

```
$ go tool pprof -top -alloc_space mem.out

File: go-asn1plus.test
Type: alloc_space
Time: Jun 16, 2025 at 8:35pm (PDT)
Showing nodes accounting for 714.03MB, 99.41% of 718.25MB total
Dropped 27 nodes (cum <= 3.59MB)
      flat  flat%   sum%        cum   cum%
  338.02MB 47.06% 47.06%   338.02MB 47.06%  strings.(*Builder).WriteString (inline)
   56.50MB  7.87% 54.93%    56.50MB  7.87%  github.com/JesseCoretta/go-asn1plus.init.func3
      54MB  7.52% 62.45%       54MB  7.52%  github.com/JesseCoretta/go-asn1plus.init.func6
      32MB  4.46% 66.90%       32MB  4.46%  reflect.packEface
   31.50MB  4.39% 71.29%   250.01MB 34.81%  github.com/JesseCoretta/go-asn1plus.BenchmarkEncodeDirectoryString
   26.50MB  3.69% 74.98%    26.50MB  3.69%  github.com/JesseCoretta/go-asn1plus.implicitOptions (inline)
   23.50MB  3.27% 78.25%   464.02MB 64.60%  github.com/JesseCoretta/go-asn1plus.Unmarshal
   21.50MB  2.99% 81.24%   102.50MB 14.27%  github.com/JesseCoretta/go-asn1plus.EncodingRule.New
   21.50MB  2.99% 84.24%    21.50MB  2.99%  reflect.New
   18.50MB  2.58% 86.81%    18.50MB  2.58%  github.com/JesseCoretta/go-asn1plus.EncodingRule.newTLV (inline)
      18MB  2.51% 89.32%    47.50MB  6.61%  github.com/JesseCoretta/go-asn1plus.encodeTLV
   17.50MB  2.44% 91.75%   218.51MB 30.42%  github.com/JesseCoretta/go-asn1plus.Marshal
   14.50MB  2.02% 93.77%    24.50MB  3.41%  github.com/JesseCoretta/go-asn1plus.getTLV
      14MB  1.95% 95.72%       14MB  1.95%  github.com/JesseCoretta/go-asn1plus.(*DERPacket).Append
   13.50MB  1.88% 97.60%   357.02MB 49.71%  github.com/JesseCoretta/go-asn1plus.unmarshalSequence
       9MB  1.25% 98.85%    70.50MB  9.82%  github.com/JesseCoretta/go-asn1plus.writeTLV
       4MB  0.56% 99.41%        4MB  0.56%  reflect.(*structType).Field
         0     0% 99.41%    24.50MB  3.41%  github.com/JesseCoretta/go-asn1plus.(*DERPacket).TLV
         0     0% 99.41%   464.02MB 64.60%  github.com/JesseCoretta/go-asn1plus.BenchmarkDecodeDirectoryString
         0     0% 99.41%       79MB 11.00%  github.com/JesseCoretta/go-asn1plus.PrintableString.write
         0     0% 99.41%      155MB 21.58%  github.com/JesseCoretta/go-asn1plus.adapterForValue
         0     0% 99.41%    29.50MB  4.11%  github.com/JesseCoretta/go-asn1plus.getBuf (inline)
         0     0% 99.41%      155MB 21.58%  github.com/JesseCoretta/go-asn1plus.lookupAdapter
         0     0% 99.41%   108.50MB 15.11%  github.com/JesseCoretta/go-asn1plus.marshalPrimitive
         0     0% 99.41%   168.50MB 23.46%  github.com/JesseCoretta/go-asn1plus.marshalValue
         0     0% 99.41%       60MB  8.35%  github.com/JesseCoretta/go-asn1plus.marshalViaAdapter
         0     0% 99.41%   338.02MB 47.06%  github.com/JesseCoretta/go-asn1plus.mkerrf
         0     0% 99.41%    21.50MB  2.99%  github.com/JesseCoretta/go-asn1plus.toPtr
         0     0% 99.41%   440.52MB 61.33%  github.com/JesseCoretta/go-asn1plus.unmarshalValue
         0     0% 99.41%        4MB  0.56%  reflect.(*rtype).Field
         0     0% 99.41%       32MB  4.46%  reflect.Value.Interface (inline)
         0     0% 99.41%       32MB  4.46%  reflect.valueInterface
         0     0% 99.41%   110.50MB 15.38%  sync.(*Pool).Get
         0     0% 99.41%   714.03MB 99.41%  testing.(*B).launch
         0     0% 99.41%   714.54MB 99.48%  testing.(*B).runN
```

#### 20 hottest lines by allocated bytes

```
$ go tool pprof -alloc_space -lines -nodecount=20 -top mem.out

File: go-asn1plus.test
Type: alloc_space
Time: Jun 16, 2025 at 8:35pm (PDT)
Showing nodes accounting for 707.02MB, 98.44% of 718.25MB total
Dropped 32 nodes (cum <= 3.59MB)
Showing top 20 nodes out of 62
      flat  flat%   sum%        cum   cum%
  338.02MB 47.06% 47.06%   338.02MB 47.06%  strings.(*Builder).WriteString /home/jc/go/pkg/mod/golang.org/toolchain@v0.0.1-go1.23.9.linux-amd64/src/strings/builder.go:108 (inline)
   56.50MB  7.87% 54.93%    56.50MB  7.87%  github.com/JesseCoretta/go-asn1plus.init.func3 /home/jc/dev/go-asn1plus/der.go:208
      54MB  7.52% 62.45%       54MB  7.52%  github.com/JesseCoretta/go-asn1plus.init.func6 /home/jc/dev/go-asn1plus/pkt.go:429
      32MB  4.46% 66.90%       32MB  4.46%  reflect.packEface /home/jc/go/pkg/mod/golang.org/toolchain@v0.0.1-go1.23.9.linux-amd64/src/reflect/value.go:135
   31.50MB  4.39% 71.29%   250.01MB 34.81%  github.com/JesseCoretta/go-asn1plus.BenchmarkEncodeDirectoryString /home/jc/dev/go-asn1plus/pkt_test.go:798
   26.50MB  3.69% 74.98%    26.50MB  3.69%  github.com/JesseCoretta/go-asn1plus.implicitOptions /home/jc/dev/go-asn1plus/opts.go:60 (inline)
   21.50MB  2.99% 77.97%    21.50MB  2.99%  reflect.New /home/jc/go/pkg/mod/golang.org/toolchain@v0.0.1-go1.23.9.linux-amd64/src/reflect/value.go:3322
   18.50MB  2.58% 80.55%    18.50MB  2.58%  github.com/JesseCoretta/go-asn1plus.EncodingRule.newTLV /home/jc/dev/go-asn1plus/er.go:83 (inline)
   17.50MB  2.44% 82.98%    17.50MB  2.44%  github.com/JesseCoretta/go-asn1plus.Marshal /home/jc/dev/go-asn1plus/runtime.go:26
      14MB  1.95% 84.93%       14MB  1.95%  github.com/JesseCoretta/go-asn1plus.(*DERPacket).Append /home/jc/dev/go-asn1plus/der.go:111
      12MB  1.67% 86.60%       12MB  1.67%  github.com/JesseCoretta/go-asn1plus.EncodingRule.New /home/jc/dev/go-asn1plus/er.go:54
      12MB  1.67% 88.27%       12MB  1.67%  github.com/JesseCoretta/go-asn1plus.Unmarshal /home/jc/dev/go-asn1plus/runtime.go:233
   11.50MB  1.60% 89.87%    11.50MB  1.60%  github.com/JesseCoretta/go-asn1plus.Unmarshal /home/jc/dev/go-asn1plus/runtime.go:231
   11.50MB  1.60% 91.48%    11.50MB  1.60%  github.com/JesseCoretta/go-asn1plus.getTLV /home/jc/dev/go-asn1plus/tlv.go:153
      11MB  1.53% 93.01%       11MB  1.53%  github.com/JesseCoretta/go-asn1plus.encodeTLV /home/jc/dev/go-asn1plus/tlv.go:127
    9.50MB  1.32% 94.33%     9.50MB  1.32%  github.com/JesseCoretta/go-asn1plus.EncodingRule.New /home/jc/dev/go-asn1plus/er.go:65
    9.50MB  1.32% 95.65%     9.50MB  1.32%  github.com/JesseCoretta/go-asn1plus.unmarshalSequence /home/jc/dev/go-asn1plus/seq.go:164
       9MB  1.25% 96.91%        9MB  1.25%  github.com/JesseCoretta/go-asn1plus.writeTLV /home/jc/dev/go-asn1plus/tlv.go:202
       7MB  0.97% 97.88%        7MB  0.97%  github.com/JesseCoretta/go-asn1plus.encodeTLV /home/jc/dev/go-asn1plus/tlv.go:110
       4MB  0.56% 98.44%        4MB  0.56%  github.com/JesseCoretta/go-asn1plus.unmarshalSequence /home/jc/dev/go-asn1plus/seq.go:162
```
