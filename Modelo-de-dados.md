![Diagrama de classes](http://yuml.me/7f695466)

```
[Evento|nome:string;eventoPrincipal:string;sigla:string;dataEHoraDeInicio:datetime;palavrasChave:string;logotipo:string;imagemDeDivulgacao:string;realizador:Pessoa;cidade:string;uf:string;endereco:string;cep:string], 
[Pessoa|nome:string;email:string;], 
[PessoaFisica], 
[PessoaJuridica], 
[Usuario|nome:string;senha:string;papeis:Array(PapelDeUsuario)],
[PapelDeUsuario|nome:string], 
[Evento]0..*- realizador   >1[Pessoa],
[Pessoa]^-[PessoaFisica], 
[Pessoa]^-[PessoaJuridica], 
[Usuario]1..*- papeis do usuario\n >1[PapelDeUsuario],
[Pessoa]^-[Autor],
[Autor|artigos:Array(Artigo)]
[ArtigoCientifico|titulo:string;autores:Array(Autor);evento:EventoCientifico],
[ArtigoCientifico]0..*->1[EventoCientifico]
[Evento]^-[EventoCientifico]
[EventoCientifico|]
```
