| Test Case | Entrada | Saída Esperada |
|:-:|:-:|:-:|
| 1 | other = objeto PreambleDiff | True |
| 2 | other = NULL, o outro input se tornal irrelevante | false |
| 3 | other = objeto String | false |
| 4 | other.newPreamble = "same" this.newPreamble = "same" other.originalPreamble = "same" this.originalPreamble = "same" | true |
| 5 | other.newPreamble = "same" this.newPreamble = "diff" other.originalPreamble = "same" this.originalPreamble = "diff" | false |
| 6 | other.newPreamble = "same" this.newPreamble = "same" other.originalPreamble = "same" this.originalPreamble = "diff" | false |
| 7 | other.newPreamble = "same" this.newPreamble = "diff" other.originalPreamble = "same" this.originalPreamble = "same" | false |