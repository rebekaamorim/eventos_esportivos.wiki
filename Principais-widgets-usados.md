## AppBar
#### Principais propriedades
- *title:* Define o título.
- actions: Uma lista de widgets que são exibidos na área, geralmente são botões ou ícones de ação.
- leading: Um widget que é exibido antes do título na AppBar, geralmente é usado para um botão de voltar ou de 
menu.
- bottom: Um widget que é exibido na parte inferior da AppBar, geralmente usado para guias.
- backgroundColor: Define a cor de fundo da AppBar.
- iconTheme: Define o tema dos ícones na AppBar.
- actionsIconTheme: Define o tema dos ícones de ação na AppBar.
- textTheme: Define o tema do texto na AppBar.
- centerTitle: Um booleano que controla se o título deve ser centralizado.
- titleSpacing: Define o espaçamento entre o leading e o título, ou entre o título e os actions.
- toolbarOpacity: Define a opacidade da AppBar.

## Container
#### Principais propriedades
- child: O widget filho do Container.
- alignment: A alinhamento do filho dentro do Container.
- padding: O espaçamento interno do Container.
- margin: O espaçamento externo do Container.
- color: A cor de fundo do Container.
- decoration: A decoração aplicada ao Container, que pode incluir cor, gradiente, bordas, etc.
- width: A largura do Container.
- height: A altura do Container.
- constraints: Restrições de tamanho impostas ao Container.
- transform: Uma transformação aplicada ao filho do Container.
- clipBehavior: Como o filho do Container deve ser cortado em relação aos limites do Container.
- constraints: As restrições de tamanho impostas ao Container.
- transformAlignment: O alinhamento da transformação aplicada ao filho do Container.
- width: A largura do Container.
- height: A altura do Container.

## Text
#### Principais propriedades
- data (String): O texto a ser exibido.
- style (TextStyle): Define o estilo do texto, como a cor, o tamanho da fonte, a família da fonte, entre outros.
- textAlign (TextAlign): Define o alinhamento do texto dentro de seu contêiner.
- textDirection (TextDirection): Define a direção do texto, usado principalmente para idiomas que são lidos da direita para a esquerda.
- overflow (TextOverflow): Define como o texto deve ser tratado se ele for maior do que o espaço disponível, se deve ser truncado, cortado ou mostrado em várias linhas.
- maxLines (int): O número máximo de linhas que o texto deve ocupar.
- textScaleFactor (double): Define o fator de escala do texto, usado para ajustar o tamanho do texto com base nas configurações de acessibilidade do dispositivo.
- textWidthBasis (TextWidthBasis): Define como a largura do texto deve ser calculada em relação ao contêiner em que está contido.
- textHeightBehavior (TextHeightBehavior): Define como a altura do texto deve ser calculada em relação ao contêiner em que está contido.
- locale (Locale): Define a localização específica do texto, que pode afetar a formatação de datas, números e outros elementos dependentes do idioma.
- textScaleFactor (double): Define o fator de escala do texto, usado para ajustar o tamanho do texto com base nas configurações de acessibilidade do dispositivo.

## InputDecoration
## Principais propriedades
- icon: Um ícone opcional a ser exibido antes do campo de entrada.
- labelText: O texto a ser exibido como rótulo acima do campo de entrada quando ele não está focado.
- labelStyle: O estilo do texto do rótulo.
- hintText: Texto que aparece dentro do campo de entrada quando ele está vazio e não focado, indicando o que o campo deve conter.
- hintStyle: O estilo do texto de dica.
- errorText: O texto a ser exibido abaixo do campo de entrada para indicar um erro.
- errorStyle: O estilo do texto de erro.
- errorMaxLines: O número máximo de linhas que o texto de erro pode ocupar.
- prefixIcon: Um ícone opcional que aparece antes do texto do campo de entrada.
- suffixIcon: Um ícone opcional que aparece após o texto do campo de entrada.
- prefix: Um widget opcional que aparece antes do texto do campo de entrada.
- suffix: Um widget opcional que aparece após o texto do campo de entrada.
- counter: Um widget opcional que aparece após o campo de entrada para exibir uma contagem de caracteres.

## MaterialButtom
### Principais propriedades
- onPressed (VoidCallback): Uma função de retorno de chamada que é chamada quando o botão é pressionado.
- onLongPress (VoidCallback): Uma função de retorno de chamada que é chamada quando o botão é pressionado e mantido por um longo tempo.
- textStyle (TextStyle): O estilo do texto dentro do botão.
- color (Color): A cor de fundo do botão quando ele está ativado.
- disabledColor (Color): A cor de fundo do botão quando ele está desativado.
- elevation (double): A elevação do botão, controlando a sombra.
- padding (EdgeInsetsGeometry): O preenchimento interno do botão.
- shape (ShapeBorder): A forma do botão, que pode ser uma borda arredondada, quadrada, etc.
- clipBehavior (Clip): Como o conteúdo do botão deve ser cortado em relação aos limites do botão.
- focusColor (Color): A cor que o botão deve ter quando ele tem foco.
- hoverColor (Color): A cor que o botão deve ter quando o cursor do mouse está sobre ele.
- highlightColor (Color): A cor que o botão deve ter quando ele é pressionado.
- splashColor (Color): A cor do efeito de respingo que é exibido quando o botão é tocado.

## ListTile
#### Principais propriedades
- leading (Widget): Um widget exibido antes do título do ListTile, geralmente usado para exibir um ícone ou uma imagem à esquerda do título.
- title (Widget): O widget que contém o título principal do ListTile.
- subtitle (Widget): O widget que contém um subtítulo opcional abaixo do título principal do ListTile.
- trailing (Widget): Um widget exibido após o título do ListTile, geralmente usado para exibir um ícone ou uma ação à direita do título.
- isThreeLine (bool): Define se o ListTile deve ter três linhas de conteúdo. Se definido como verdadeiro, o subtitle pode ser maior.
- dense (bool): Define se o ListTile deve ter uma altura menor e conteúdo mais compacto.
- contentPadding (EdgeInsetsGeometry): O preenchimento interno do ListTile.
- selected (bool): Define se o ListTile está selecionado. Isso afeta a aparência do ListTile quando ele está selecionado.
- enabled (bool): Define se o ListTile está habilitado para interação.
- onTap (void Callback): Uma função de retorno de chamada que é chamada quando o ListTile é tocado.
- selectedTileColor (Color): A cor de fundo do ListTile quando ele está selecionado.
- shape (ShapeBorder): A forma do ListTile, que pode ser uma borda arredondada, quadrada, etc.
- tileColor (Color): A cor de fundo do ListTile.
- focusColor (Color): A cor que o ListTile deve ter quando ele tem foco.