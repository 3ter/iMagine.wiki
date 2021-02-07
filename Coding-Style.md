# Prefix package variables

To prevent polluting the namespace package variables should be prefixed with `global` (or `Global` if exported, which should be even rarer).
```go
package scene

var globalMenuItems = []*mainMenuItem{
	{"Demo", "Demo", "selected"},
	{"Start", "Beach", "unselected"},
	{"Quit", "Quit", "unselected"},
}
```
