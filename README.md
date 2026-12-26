```scala
import Std.Console.{Console, SystemConsole}

effect Person {
  fn makes() -> String
  fn works() -> String
  fn writes() -> String
  fn types() -> String
  fn oshi() -> String
}

handler Alliana: Person {
  fn makes() { "Emela, the language you are reading" }
  fn works() { "Tech lead at Emobi, software engineer elsewhere" }
  fn writes() { "TypeScript, Go and Emela, in Neovim" }
  fn types() { "on an HHKB Professional HYBRID Type-S and a Cornix LP" }
  fn oshi() { "周央サンゴ" }
}

fn main() {
  with SystemConsole, Alliana {
    console <- Console
    me <- Person
    [me.makes(), me.works(), me.writes(), me.types(), me.oshi()]
      |> List.each(console.print_line)
  }
}
```

[Emela](https://github.com/emela-lang/emela) · [Emobi](https://emobi.co.jp) · [周央サンゴ](https://youtube.com/@SuoSango)

[ab2m.link](https://ab2m.link) · [Mastodon](https://mstdn.maud.io/@ab2m)
