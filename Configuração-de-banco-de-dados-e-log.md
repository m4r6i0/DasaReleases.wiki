>  Editar o arquivo de configuração da app para salver log e acesso a base de dados. Procure pelo arquivo..: `DAsaImportacaoDeConvenios.exe.config`

Para alterar conexão com BD procure a linha > connectionStrings
Altere o item a seguir

 ` add name="DasaConnection" connectionString="Persist Security Info=False;User ID=**xxx**;Password=**xxx**;Initial Catalog=Dasa;Data Source=**SERVIDOR_BD\INSTANCIA**;"`



![](https://uploaddeimagens.com.br/images/001/079/522/original/DASAConnecstring.jpg?1504810633)



> Alterar caminho do Log de registros do sistema

procure pela tag Log4net no arquivo e modifique a linha a seguir

  `file value="c:\temp\caminho_do_log\"`



![](https://uploaddeimagens.com.br/images/001/079/488/original/log4netdasa.jpg?1504808428)