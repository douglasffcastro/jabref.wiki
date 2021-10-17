# Tabela de Casos de Teste

| Test Case | Entrada | Saída Esperada |
|:-:|:-|:-:|
| 1 | other = objeto PreambleDiff | True |
| 2 | other = NULL, o outro input se tornal irrelevante | False |
| 3 | other = objeto String | False |
| 4 | other.newPreamble = "same" <br /> this.newPreamble = "same" <br /> other.originalPreamble = "same" <br /> this.originalPreamble = "same" | True |
| 5 | other.newPreamble = "same" <br /> this.newPreamble = "diff" <br /> other.originalPreamble = "same" <br /> this.originalPreamble = "diff" | False |
| 6 | other.newPreamble = "same" <br /> this.newPreamble = "same" <br /> other.originalPreamble = "same" <br /> this.originalPreamble = "diff" | False |
| 7 | other.newPreamble = "same" <br /> this.newPreamble = "diff" <br /> other.originalPreamble = "same" <br /> this.originalPreamble = "same" | False |