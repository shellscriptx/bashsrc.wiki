### Biblioteca: [gtk.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/gtk.sh)
***
### Descrição:

Implementa funções que utilizam a ferramenta (yad) na criação de GUI (GTK+).

***

|Dependência|Descrição|
|-|-|
|yad (0.27 ou superior)|Caixas de diálogo do GTK+ em shell scripts|

***
## widgets

O tipo `gtk_widget_*` é uma estrutura com propriedades especificas de uma ferramenta e deve ser incorporada a um objeto **gtk**.

|Tipo|
|-|
|[gtk_widget_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_t)|
|[gtk_widget_column_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_column_t)|
|[gtk_widget_button_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_button_t)|
|[gtk_widget_bar_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_bar_t)|
|[gtk_widget_tab_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_tab_t)|
|[gtk_widget_scale_mark_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_scale_mark_t)|
|[gtk_widget_file_filter_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_file_filter_t)|
> Obs: esse tipo de estrutura não pode ser chamada diretamente pela função `gtk.show`.
***
## Objetos

Um objeto **gtk** é uma estrutura constituída por atributos, valores, propriedades e widgets que compõem o design do formulário principal.

|Tipo|
|-|
|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|
|[gtk_calendar_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_calendar_t)|
|[gtk_color_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_color_t)|
|[gtk_dnd_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_dnd_t)|
|[gtk_entry_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_entry_t)|
|[gtk_file_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_file_t)|
|[gtk_font_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_font_t)|
|[gtk_form_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_form_t)|
|[gtk_icons_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_icons_t)|
|[gtk_list_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_list_t)|
|[gtk_multi_progress_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_multi_progress_t)|
|[gtk_picture_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_picture_t)|
|[gtk_print_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_print_t)|
|[gtk_progress_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_progress_t)|
|[gtk_scale_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_scale_t)|
|[gtk_text_info_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_text_info_t)|
***

## struct gtk_widget_t

A estrutura `gtk_widget_t` é constituída por um conjunto de propriedades que implementam múltiplos objetos e definem suas características. Tais como: tipo, etiqueta, ícone, código de retorno, valor e etc. Tal objeto é incorporado ao formulário principal.
 
|Membro|Tipo|Descrição|
|-|-|-|
|type|flag|Tipo do objeto. (flags: `button`, `passwordbox`, `spin_button`, `entry`, `readonlybox`, `checkbox`, `combobox`, `combobox_edit`, `entry_complete`, `file_select`, `files_select`, `file_create`, `dir_select`, `dir_create`, `font_button`, `date_button`, `scale_button`, `color_button`, `toogle_button`, `label`, `textbox`)|
|label|str|Texto a ser exibido no objeto.|
|icon|str|Ìcone|
|tooltip|str|Dica apresentada sobre a ferramenta.|
|id|uint|Código de retorno do objeto. (somente: `gtk_button`)|
|value|str|Valor ou parâmetro suportado pelo objeto.|
|exec|str|Associa o comando ao evento click se `widget_call` for omitido. (Somente: `toogle_button` ou `button`)|
|widget_call|var|Associa o objeto `gtk` ao evento click. (Somente: `toogle_button` ou `button`)|

#### Exemplo (widget):

Criando uma janela simples contendo um botão e uma caixa de seleção com 4 itens.

```bash
#!/bin/bash

source builtin.sh
source array.sh
source gtk.sh

var distros array_t         # Implementa distros com o tipo 'array_t'.
var main gtk_form_t         # Janela principal
var widget[2] gtk_widget_t  # Criando dois widgets

# Os itens do combobox.
distros=(
'Debian'
'Slackware'
'Archlinux'
'Redhat'
)

# DEFININDO AS PROPRIEDADES DOS WIDGET'S
# Combobox
widget[0].type = combobox                   # Tipo
widget[0].value = "$(distros.join '!')"     # Os elementos do combobox são delimitados pelo caractere '!'. Exemplo: valor1!valor2!valor3 ...
widget[0].label = 'Distro:'                 # Texto

# Botão
widget[1].type = button
widget[1].label = 'Instalar'
widget[1].icon = 'gtk-execute'

# Janela principal
main.window.title = 'Instalação'
main.window.text = '<b>Selecione a distribuição Linux que deseja instalar.</b>'
main.window.no_buttons = true   # Remove os botões principais.
main.widgets = widget           # Anexando o array widget ao objeto principal.

gtk.init main   # Inicializando
gtk.show main   # Exibindo.
```

#### Saída:

![](https://gist.githubusercontent.com/shellscriptx/ec371dfe4b3249812041acf1608601b6/raw/53e6d1fc5a60aee5a5154ce7cad804a065f133d2/img1.png)
***
## struct gtk_widget_column_t

A estrutura `gtk_widget_column_t` contém o tipo e o título da coluna a ser criada.

|Membro|Tipo|Descrição
|-|-|-|
|type|flag|Tipo da coluna. (flags: `text`, `number`, `size`, `float`, `checkbox`, `radiobox`, `progressbar`, `hide`, `tooltip`)|
|label|str|Título da coluna.|

***
## struct gtk_widget_button_t

A estrutura `gtk_widget_button_t` contém as propriedades dos botões principais localizados no rodapé do formulário.

|Membro|Tipo|Descrição|
|-|-|-|
|label|str|Etiqueta.|
|tooltip|str|Dica de ferramenta|
|icon|str|Ícone|
|id|uint|Código de retorno|

#### Exemplo (gtk_widget_button_t):
```bash
#!/bin/bash

source builtin.sh
source gtk.sh

# Criando um array de 4 botões.
var botao[4] gtk_widget_button_t

# Janela principal
var editor gtk_text_info_t

# Configurando os botões.
botao[0].label = 'Sair'			# Etiqueta
botao[0].icon = gtk-quit		# Ícone (pode ser um  gtk-stock-icon ou arquivo)
botao[0].tooltip = 'Sai sem salvar.'	# Dica
botao[0].id = 4                         # Código de retorno

botao[1].label = 'Novo'
botao[1].icon = document-new
botao[1].tooltip = 'Novo documento.'
botao[1].id = 1

botao[2].label = 'Abrir'
botao[2].icon = document-open
botao[2].tooltip = 'Abrir arquivo.'
botao[2].id = 2

botao[3].label = 'Salvar'
botao[3].icon = document-save
botao[3].tooltip = 'Salva as alterações.'
botao[3].id = 0

editor.window.title = 'Editor de texto'
editor.window.text = 'Conteúdo:'
editor.filename = 'doc.txt'		# Lê o Arquivo
editor.editable = true			# Abre o arquivo em modo de editação
editor.fore = white			# Cor do texto
editor.back = black			# Cor de fundo

# Incorporando o array de botões a janela.
editor.window.buttons = botao	# Nome do array

# Inicializar/Exibir
gtk.init editor
gtk.show editor
```
#### Saída:
![](https://gist.githubusercontent.com/shellscriptx/ec371dfe4b3249812041acf1608601b6/raw/5cef8bb0d05c1da0db8b25d04e5bdcf85c4f609e/img5.png)
***
## struct gtk_widget_bar_t

A estrutura `gtk_widget_bar_t` define o tipo e o texto da barra de progresso em execução.

|Membro|Tipo|Descrição|
|-|-|-|
|type|flag|Tipo da barra de progresso. (flags: `normal`, `reverse`, `pulse`)|
|label|str|Etiqueta.|
***
## struct gtk_widget_tab_t

A estrutura 'gtk_widget_tab_t' define os atributos da guia que é incorporada ao objeto `gtk_notebook_t`.

|Membro|Tipo|Descrição|
|-|-|-|
|label|str|Título da guia.|
|icon|flag|Ícone.|
|tooltip|str|Texto do popup de dica da ferramenta.|
***
## struct gtk_widget_scale_mark_t

A estrutura 'gtk_widget_scale_mark_t' cria marcações para valores definidos em escala e deve ser incorporado ao objeto `gtk_scale_t`.

|Membro|Tipo|Descrição|
|-|-|-|
|label|str|Etiqueta.|
|value|int|Valor atribuído à marcação.|
***
## struct gtk_widget_file_filter_t

Define as configurações de filtro para o nome do arquivo.

|Membro|Tipo|Descrição|
|-|-|-|
|name|str|Nome/Descrição do arquivo.|
|filter|str|Filtro de extensão por globbing. Exemplo: `*.jpeg *.jpg *.png ...`|

## struct gtk_window_t

A estrutura `gtk_window_t` contém as definições gerais da janela, tais como: design, comportamento, tipo e etc. Por padrão ela implementa todas as estruturas `gtk` instanciadas exceto `gtk_widget_*`.

|Membro|Tipo|Descrição|
|-|-|-|
|title|str|Título da janela.|
|icon|file|Ícone. (Caminho completo do icone)|
|width|uint|Largura.|
|height|uint|Altura|
|posx|uint|Posição X.|
|posy|uint|Posição Y.|
|geometry|str|Dimensões e coordenadas da janela. (formato: `WxH+X+Y`)|
|timeout|uint|Tempo limite.|
|timeout_indicator|flag|Posição do indicador de tempo restante. (flags: `top`, `bottom`, `left`, `right`)|
|text|str|Texto da janela.|
|text_align|flag|Alinhamento do texto. (flags: `left`, `center`, `right`, `fill`)|
|image|file|Imagem de fundo.|
|image_on_top|bool|Mostrar imagem acima do widget principal.|
|icon_theme|str|Defina o ícone do tema ao invés de usar o default.|
|expander|str|Esconder a janela principal com expansor.|
|buttons|[gtk_widget_button_t[]](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_button_t)|Array do objeto que contém a estrutura do botão.|
|no_buttons|bool|Nâo mostrar botões. (padrão: `false`)|
|buttons_layout|flag|Layout do botão. (flags: `spread`, `edge`, `start`, `end` ou `center`)|
|no_markup|bool|Não usar linguagem de marcação no texto do diálogo|
|no_escape|bool|Não fecha a janela se a tecla de escape (ESC) for pressionada.|
|borders|uint|Largura da borda.|
|always_print_result|bool|Suprimir o resultado de saída.|
|response|uint|Definir a resposta padrão para `Ctrl+Enter`.|
|selectable_labels|bool|O texto de diálogo pode ser selecionado.|
|sticky|bool|Definir janela sticky.|
|fixed|bool|Definir janela não redimensionável.|
|on_top|bool|Colocar janela no topo.|
|center|bool|Centralizar janela.|
|mouse|bool|Colocar janela na posição do mouse.|
|undecorated|bool|Janela sem decoração.|
|skip_taskbar|bool|Não mostrar a janela na barra de tarefas.|
|maximized|bool|Definir janela maximizada.|
|fullscreen|bool|Definir janela em toda a tela.|
|no_focus|bool|Janela de diálogo sem foco.|
|close_on_unfocus|bool|Fechar janela quando for definida sem foco.|
|splash|bool|Definir janela como splashscreen.|
|plug|str|Tipo especial de diálogo para XEMBED (_em desenvolvimento_)|
|tabnum|uint|Número guia desta caixa de diálogo (_em desenvolvimento_)|
|parent_win|str|XID da janela parente.|
|kill_parent|flag|Enviar SIGNAL para o parente. Veja signal(7) para mais detalhes.|
|print_xid|bool|Imprimir o id da janela X em stderr.| 
|stdout|str|Redirecionar a saída padrão.|
|stderr|str|Redirecionar a saída de erro.|
|update|bool|Atualização automática de propriedades. Quando ativada as propriedades e estruturas de objetos gtk_widget_* incorporados ao formulário principalmente tem seus valores atualizados após a chamada da função `gtk.show`.|
> Obs: Por omissão as opções booleanas assumem o valor `false`.
***
## struct gtk_calendar_t

Caixa de diálogo de calendário.

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|day|uint|Dia do calendário.|
|month|uint|Mẽs.|
|year|uint|Ano.|
|details|file| Defina o nome do arquivo com detalhes da data.|
|show_weeks|bool|Mostrar números de semana no lado esquerdo do calendário.|
> Obs: Por omissão as opções booleanas assumem o valor `false`.

#### Exemplo (calendar):

```bash
#!/bin/bash
  
source builtin.sh
source gtk.sh   # gtk+

# Criando objeto 'calendar'.
var calendario gtk_calendar_t

# Configurações.
calendario.window.title = 'Calendário'
calendario.window.text = '<b>Selecione a data do seu aniversário</b>' # negrito (html)
# Definindo previamente uma data.
calendario.day = 20     # dia
calendario.month = 10   # mês
calendario.year = 1982  # ano

# Inicializando
gtk.init calendario
gtk.show calendario
```
#### Saída:
![](https://gist.githubusercontent.com/shellscriptx/ec371dfe4b3249812041acf1608601b6/raw/821f19068b1c1be1429ff14345e789abe82cb549/img2.png)
***
## struct gtk_color_t

Caixa de diálogo para seleção de cores.

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|init_color|str|Definir o valor de cor inicial.|
|gtk_palette|bool| Mostrar paleta de cor.|
|palette|file|Define o arquivo de paleta de cores. (padrão: `/etc/X11/rgb.txt`)|
|expand_palette|bool|Paleta expandida|
|mode|flag|Definir modo de saída para MODE. (flags: `hex` (padrão), `rgb`)|
|extra|bool|Use o formato #rrrrggggbbbb ao invés de #rrggbb.|
|alpha|bool|Adicionar opacidade ao valor de saída da cor.|
> Obs: Por omissão as opções booleanas assumem o valor `false`.

#### Exemplo (color):

```bash
#!/bin/bash
  
source builtin.sh
source gtk.sh

# Diálogo para seleção de cores.
var cor gtk_color_t

# Configurações
cor.window.title = 'Paleta de cores'
cor.window.text = '<b>Altere os valores para obter a cor desejada.</b>'
cor.window.text_align = center  # Centraliza o texto.

cor.gtk_palette = true  # Exibe a paleta de cores.
cor.init_color = blue   # Cor inicial (azul).
                        # Utilize flags para nome de cores
                        # ou notações em hexadecimal e rgb.
                        # Exemplo: blue = #0000FF
                        # cor.init_color = '#0000FF' /* OK */

# Inicializando/Exibindo.
gtk.init cor
gtk.show cor
```
#### Saída:
![](https://gist.githubusercontent.com/shellscriptx/ec371dfe4b3249812041acf1608601b6/raw/9c36ee985cf99297253a0cee75963e13b294aba8/img3.png)
***
## struct gtk_dnd_t

Caixa de diálogo drag-n-drop.

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|tooltip|bool|Dica de ferramenta. (Utilizar a opção `[gtk_object].window.text`)|
|command|str|Executar comando.|

#### Exemplo  (drag-n-drop):
```bash
#!/bin/bash

source builtin.sh
source gtk.sh

# Arrasta e solta (drag-n-drop)
var main gtk_dnd_t

main.window.title = 'Executar'
main.window.text = 'Arraste e solte aqui o arquivo que deseja abrir.'
main.window.image = 'run-icon.png'  # Imagem de fundo
main.tooltip = true         # Se habilitado, utiliza o texto principal acima como dica.
main.command = 'xdg-open'   # Executa o comando 'xdg-open' recebendo como
                            # primeiro argumento o caminho completo do arquivo.
                            # xdg-open: abre o arquivo com o aplicativo preferido.

# Inicializando/Exibindo.
gtk.init main
gtk.show main
```
#### Saída:
![](https://gist.githubusercontent.com/shellscriptx/ec371dfe4b3249812041acf1608601b6/raw/369590dcc7e1e14ade85305d9123d5e914214555/img4.png)
***
## struct gtk_entry_t

Caixa de diálogo com entrada de texto ou combo-box.

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|entry_label|str|Rótulo da entrada.|
|entry_text|str|Texto de entrada.|
|hide_text|str|Ocultar texto de entrada.|
|completion|bool|Use complemento ao invés de combo-box.|
|numeric|bool|Use o botão de rotação para entrada do texto.|
|licon|str|Ícone de entrada a esquerda.|
|licon_action|str|Ação do Ícone entrada a esquerda.|
|ricon|str|Ícone de entrada a direita.|
|ricon_action|str|Ação do ícone de entrada a direita.|
|num_output|bool|Retorna o índice do item.|
> Obs: Por omissão as opções booleanas assumem o valor `false`.
***
## struct gtk_file_t

Caixa diálogo de seleção de arquivo.

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|filename|str|Nome do arquivo.|
|file_filter|[gtk_widget_file_filter_t[]](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_file_filter_t)|Filtro(s) de extensão para nomes de arquivos.|
|multiple|bool|Selecionar múltiplos arquivos.| 
|directory|bool|Somente diretório.|
|save|bool|Ativar modo de salar.|
|separator|str|Delimitador de saída.|
|quoted_output|bool|Ativa quote shell de saída.|
|confirm_overwrite|str|Texto de confirmação se o arquivo já existe.|
> Obs: Por omissão as opções booleanas assumem o valor `false`.
***
## struct gtk_font_t

Caixa de diálogo de seleção de fonte.

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|fontname|str|Fonte inicial. fontname é uma string com representação de fonte no formato `[fonte] [stilo] [tamanho]`.|
|preview|str|Texto de pré-visualização.|
|separate_output|bool|Saída separada da descrição de fonte selecionada.|
|separator|str|Definir o caractere separador de saída. O padrão é `\|`.|
|quoted_output|bool|Os dados de saída estarão em cotações estilo shell.|
> Obs: Por omissão as opções booleanas assumem o valor `false`.
***
## struct gtk_form_t

Caixa de diálogo tipo formulário.

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|widgets|[gtk_widget_t[]](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_t)|Um array de estrutura widget contendo as propriedades da(s) ferramenta(s).|
|align|flag|Alinhamento do texto. (flags: `left`, `center`, `right`)|
|columns|uint|Definir o número de colunas no formulário. Campos serão colocados de cima para baixo.|
|separator|str|Definir o caractere separador de saída. O padrão é `\|`.|
|item_separator|str|Defina o caractere separador para valores de caixa de combinação ou de escala. O padrão é `!`.|
|date_format|str|Definir o formato para os campos de data (o mesmo que no calendário diálogo).|
|float_precision|uint|Define a precisão dos números de ponto flutuante. Por padrão é de três dígitos após o ponto.|
|complete|flag|Use um tipo específico para conclusão estendida. (flags: `any`, `all`, `regex`)|
|scroll|bool|Formulário rolável.|
|output_by_row|bool|Valores do campo de saída, linha por linha se várias colunas forem especificadas.|
|focus_field|uint|Definir campo focado.|
|cycle_read|bool|Leitura com ciclos de dados de stdin. O envio de caracteres FormFeed limpa o formulário. Este símbolo pode ser enviado com: `echo -e '\f'`.|
|quoted_output|bool|Os valores de saída estarão em cotações no estilo de shell.|
|num_output|bool|Índice de saída do elemento ativo em vez de texto para os campos da caixa de combinação.|
> Obs: Por omissão as opções booleanas assumem o valor `false`.

#### Exemplo (gtk_form_t)
```bash
#!/bin/bash

###############
# CALCULADORA #
###############

source builtin.sh
source gtk.sh

# Histórico da calculadora
export log=/tmp/cal.log

# Exibir a operação
operacao(){
	echo $1 > $log			# Salva a operação atual
	echo 1:${1:+$1}${2}		# Concatena o valor atual '$1' com o dígito pressionado '$2'
					# e rediciona a saída para o campo 'entry'.
					# Formato: NUM_CAMPO:VALOR
}

# Restaurar a última operação
desfazer(){
	# Redireciona para o primeiro campo a última operação salva.
	echo  1:$(< $log)
}

resultado(){
	# Executa a operação contida no parâmetro posicional '$1'.
	echo 1:$(($1))
}

# ATENÇÃO
# É necessário exportar as funções para chamadas em subshell's externos
# associados aos botões. 
# Formato: '@bash -c "funcao ..."'
export -f operacao desfazer resultado

var main gtk_form_t			# Janela principal
var widget[23] gtk_widget_t		# Botões da calculadora.

# Visor da calculadora (somente-leitura)
widget[0].type = readonlybox

# Preenchendo a primeira coluna com etiquetas vazias.
widget[1].type = label
widget[2].type = label
widget[3].type = label

# BOTÕES
#
# OBS: A construção dos botões foi realizada de forma verbosa afim de 
# garantir uma melhor ditática e entendimento na construção dos objetos.
# Tal procedimento poderia ser substituído por um bloco/laço já que os
# objetos em sua maioria compartilham as mesmas propriedades e padrões.
#
widget[4].type = toogle_button				# Botão com alternância. (não flat).
widget[4].label = '7'					# Texto
widget[4].exec = '@bash -c "operacao %1 7"'		# Chama a função 'operacao' passando o valor atual
							# do primeiro campo (visor da calculadora) seguido
							# do número do botão pressionado.
							#
							# Protótipo: 'FUNCAO VALOR_ATUAL NUMERO'
							#
							# Utilize o caractere porcentagem '%' seguido pelo número do campo
							# cujo valor deseja enviar.
							#
							# Formato: %NUM_CAMPO

widget[5].type = toogle_button
widget[5].label = '4'
widget[5].exec = '@bash -c "operacao %1 4"'

widget[6].type = toogle_button
widget[6].label = '1'
widget[6].exec = '@bash -c "operacao %1 1"'

widget[7].type = toogle_button
widget[7].label = '0'
widget[7].exec = '@bash -c "operacao %1 0"'

widget[8].type = toogle_button
widget[8].label = '8'
widget[8].exec = '@bash -c "operacao %1 8"'

widget[9].type = toogle_button
widget[9].label = '5'
widget[9].exec = '@bash -c "operacao %1 5"'

widget[10].type = toogle_button
widget[10].label = '2'
widget[10].exec = '@bash -c "operacao %1 2"'

widget[11].type = toogle_button
widget[11].label = ','
widget[11].exec = '@bash -c "operacao %1 ,"'

widget[12].type = toogle_button
widget[12].label = '9'
widget[12].exec = '@bash -c "operacao %1 9"'

widget[13].type = toogle_button
widget[13].label = '6'
widget[13].exec = '@bash -c "operacao %1 6"'

widget[14].type = toogle_button
widget[14].label = '3'
widget[14].exec = '@bash -c "operacao %1 3"'

widget[15].type = toogle_button
widget[15].label = '%'
widget[15].exec = '@bash -c "operacao %1 %%"'   # escapa o '%'

widget[16].type = toogle_button
widget[16].label = '÷'
widget[16].exec = '@bash -c "operacao %1 /"'

widget[17].type = toogle_button
widget[17].label = '×'
widget[17].exec = '@bash -c "operacao %1 \*"'    # escapa o '*' (globbing)

widget[18].type = toogle_button
widget[18].label = '−'
widget[18].exec = '@bash -c "operacao %1 -"'

widget[19].type = toogle_button
widget[19].label = '+'
widget[19].exec = '@bash -c "operacao %1 +"'

widget[20].type = toogle_button
widget[20].label = 'desfazer'
widget[20].exec = '@bash -c "desfazer"'	# Restaura a última operação.

widget[21].type = toogle_button
widget[21].label = 'limpar'
widget[21].exec = '@echo 1:'	# Envia um 'echo' para o primeiro campo.

widget[22].type = toogle_button
widget[22].label = '='
widget[22].exec = '@bash -c "resultado %1"'	# Executa a operação aritmética.

# Configurações da janela.
main.window.title = 'Calculadora'		# Título
main.window.no_buttons = true			# Remove os botões principais.
main.window.fixed = true			# Janela fixa.
main.window.stderr = /dev/null			# Suprime a saída de erro.
main.window.center = true			# Janela centralizada.
main.window.borders = 10			# Largura da borda.
main.columns = 6				# Número de colunas. (determina o design da calculadora)
main.widgets = widget				# Incorpora o array contendo os botões criados.

# Inicializa/Exibe
gtk.init main
gtk.show main
```
#### Saída:
![](https://gist.githubusercontent.com/shellscriptx/ec371dfe4b3249812041acf1608601b6/raw/bc2932234b09cacaaaade69b37cc0d833c06db94/img6.png)
***
## struct gtk_icons_t

Caixa de diálogo para seleção de ícones.

|Membro|Tipo|Descriçao|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|read_dir|path|Diretório que contém os arquivos .desktop a ser lidos.|
|compact|bool|Use o modo compacto. O ícone e o nome de cada item são colocados em uma única linha.|
|generic|bool|Usar o campo para nome genérico em vez de nome para o rótulo de atalho.|
|item_width|uint|Largura dos itens.|
|term|str|Padrão para o terminal. Por padrão, use `xterm -e %s` em que `%s` é substituído pelo comando.|
|sort_by_name|bool|Usar o campo nome em vez do nome do arquivo para classificar os itens.|
|descend|bool|Classificar os itens em ordem decrescente. Se os dados forem lidos de stdin, essa opção será inútil sem `sort_by_name`.|
|single_click|bool|Ativar os itens com um único clique do mouse. Esta opção pode não funcionar corretamente no caso do modo compacto.|
|listen|bool|Lear os dados do `stdin`. Os dados devem estar em ordem - `Nome`, `Dica de ferramenta`, `Ícone`, `Comando` e `Interm` separados por nova linha. InTerm é uma constante booleana (`TRUE` ou `FALSE`).|
|monitor|bool|Monitora as alterações no diretório e atualiza automaticamente o conteúdo do IconBox.|
> Obs: Por omissão as opções booleanas assumem o valor `false`.
***
## struct gtk_list_t

Caixa de diálogo do tipo lista.

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|columns|[gtk_widget_column_t[]](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_column_t)|Estrutura contendo os atributos da coluna.|
|checklist|bool|Usa caixas de seleção para a primeira coluna.|
|radiolist|bool|Usa o botão de alternância de rádio para a primeira coluna.|
|separator|str|Definir os caracteres do separador de saída.|
|multiple|bool|Permitir que várias linhas sejam selecionadas.|
|editable|bool|Permitir alterações no texto.|
|editable_cols|str|Definir a lista de colunas editáveis. Lista deve ser uma string de números separados por vírgula.|
|no_headers|bool|Não mostre cabeçalhos de coluna.|
|no_click|bool|Desative a classificação do conteúdo da coluna clicando no cabeçalho.
|no_rules_hint|bool|Não desenhe linhas pares e ímpares com cores diferentes. Esta opção depende do seu tema gtk atual e pode não funcionar.|
|grid_lines|flag|Desenhe linhas de grade do tipo na caixa de diálogo da lista. (Flags: `horizontal`, `vertical`, `both`)|
|no_selection|bool|Desativar seleção na lista.|
|print_all|bool|Imprima todos os dados da lista.|
|print_column|uint|Especifique qual coluna será impressa na saída padrão. `0` pode ser usado para imprimir todas as colunas (isto é o padrão).|
|hide_column|uint|Esconda uma coluna específica.|
|expand_column|uint|Defina a coluna expansível por padrão. `0` define todas as colunas expansíveis.|
|search_column|uint|Defina a coluna de pesquisa rápida. `0` significa desativar a pesquisa. Por padrão, busca mades na primeira coluna.|
|tooltip_column|uint|Definir a coluna com dicas de ferramentas pop-up.|
|sep_column|uint|Define a coluna do separador de linhas. Se o valor da célula dessa coluna for igual ao valor do separador de linha especificado, essa linha será desenhada como separador. O valor do separador deve ser definido.|
|sep_value|str|Defina o texto como um valor de separador de linha. Esse recurso depende muito do seu tema atual do GTK + e pode não funcionar corretamente.|
|limit|uint|Defina o número de linhas no diálogo de lista. Serão mostradas apenas as últimas N linhas. Esta opção terá efeito somente quando os dados forem lidos a partir de `stdin`.|
|wrap_width|uint|Defina a largura da coluna antes de quebrar.|
|wrap_cols|str|Define a lista de colunas envolvidas. Lista deve ser uma string de números separados por vírgula.|
|ellipsize|flag|Defina o modo de reticências para colunas de texto.  (Flags: `none`, `start`, `middle`, `end`)|
|ellipsize_cols|str|Define a lista de colunas reticulares. Lista deve ser uma string de números separados por vírgula.|
|dclick_action|str|Define o comando de clique duplo. Quando o usuário clicar duas vezes na linha, o comando será iniciado com valores de todas as colunas como argumentos. Por padrão, clicar duas vezes em selecionar linha e age como botão OK para listas simples, defina a caixa de seleção se --checklist especificada e não faz nada quando a lista é executada com a opção --multiple. Quando clicar duas vezes no especificado, o Enter atua como um clique duplo e `Ctrl+ Enter` atua como um botão OK. O comando pode conter um caractere especial `%` para definir uma posição para argumentos. Por padrão, os argumentos serão concatenados ao final do comando. Se o comando começar com @ sua saída substituirá valores da linha atual. Esta opção não funciona com `editable`.|
|select_action|str|Define o comando como uma ação quando a seleção é alterada. O comando será lançado com valores de todas as colunas como argumentos. O comando pode conter um caractere especial `%s` para definir uma posição para argumentos. Por padrão, os argumentos são concatenados ao final do comando. Esta opção não funciona com `multiple`.
|add_action|str|Define o comando como uma ação quando uma nova linha é adicionada em um menu de contexto. Comando lançado sem argumentos adicionais. A saída deste comando define os novos valores da linha.|
|regex_search|str|Use expressões regulares em busca de campos de texto.|
|listen|bool|Ler os dados de `stdin`, mesmo que os valores da linha de comando tenham sido especificados.|
|quoted_output|bool|Os valores de saída serão citados no estilo do shell.|
|float_precision|uint|Define a precisão dos números de ponto flutuante. Por padrão, a precisão é de três dígitos após o ponto.|
|value|str|O valor das colunas delimitados por `separator`.|
> Obs: Por omissão as opções booleanas assumem o valor `false`.
***
## struct gtk_multi_progress_t

Caixa de diálogo com múltiplas barras de progresso.

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|bar|[gtk_widget_bar_t[]](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_bar_t)|Estrutura contendo os atributos da barra de progresso.|
|vertical|bool|Define a orientação vertical das barras de progresso.|
|watch_bar|uint|Monitora o progresso da barra. Ao chegar 100% fechar a caixa de diálogo.|
|align|flag|Definir alinhamento de rótulos de barra. (Flags: `left` [padrão], `center`, `right`)|
|auto_close|bool|Fecha o diálogo quando 100% for alcançado para todas as barras de progresso.|
|auto_kill|bool|Matar o processo pai se o botão Cancelar for pressionado.|
> Obs: Por omissão as opções booleanas assumem o valor `false`.
***
## struct gtk_picture_t

Caixa de diálogo para exibição de imagem.

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|size|flag|Define o tamanho inicial da imagem. (Flags: `fitting`, `original`)|
|inc|uint|Definir valor de incremento para dimensionar a imagem.|
|filename|file|Nome do arquivo da imagem.|
***
## struct gtk_print_t

Caixa de diálogo de impressão.

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|type|flag|Tipo de arquivo de origem. (Flags: `text`, `image`, `raw`). O tipo `raw` é para arquivos postscript ou pdf.
|headers|bool|Adicionar cabeçalhos ao topo da página com o nome do arquivo e o número da página. Esta opção não funciona para o tipo `raw`.|
|add_preview|bool|Adicionar o botão visualizar na caixa de diálogo de impressão. Esta opção não funciona para o tipo `raw`.|
|filename|file|Define o arquivo a ser impresso.|
|fontname|str|Definir a fonte para impressão de texto. fontname é uma string com representação de fonte no formato "[FONTE] [ESTILO] [TAMANHO]". Esta opção funciona apenas para o tipo de texto.|
***
## struct gtk_progress_t

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|progress_text|str|Texto da barra de progresso.|
|percentage|uint|Porcentagem inicial.|
|rtl|bool|Inverte a direção da barra da direita para esquerda.|
|auto_close|bool|Fecha o diálogo quando chegar a 100%.|
|auto_kill|bool|Mata todos os processos filhos ao clicar no cancelar.|
|pulsate|bool|Habilita modo pulsante.|
|enable_log|str|Mostrar janela de log. Esta janela reúne todas as linhas de stdin iniciadas a partir de `#` em vez de definir rótulos de progresso apropriados. O argumento é opcional para o expansor de janelas.|
|log_on_top|bool|Definir a janela de registro acima da barra de progresso.|
|log_expanded|bool|Comece com a janela de log expandida.|
|log_height|uint|Altura da janela de log.|
**
## struct gtk_scale_t

Caixa de diálogo de escala.

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|marks|[gtk_widget_scale_mark_t[]](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_scale_mark_t)|Estrutura contendo as propriedades de marcação.|
|value|int|Valor inicial.|
|min_value|int|Valor mínimo.|
|max_value|int|Valor máximo.|
|step|int|Intervalo.|
|page|int|Tamanho de paginação. Por padrão o valor é `step * 10`.|
|print_partial|bool|Imprimir valores parciais.|
|hide_value|bool|Ocultar valor.|
|invert|bool|Exibir escala na vertical.|
|inc_buttons|bool|Exibir botões de incremento. `+` e `-`.|
***
## struct gtk_text_info_t

Caixa de diálogo para texto de informação.

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|filename|file|Nome do arquivo a ser aberto.|
|editable|bool|Permitir alterações no texto.|
|fore|flag|Cor do texto.|
|back|flag|Cor de fundo.|
|fontname|str|Fonte do texto.|
|wrap|bool|Ativar quebra de texto.|
|justify|flag|Alinhamento. (flags: `left` [padrão], `center`, `right`, `fill`)|
|margins|uint|Largura da margem.|
|tail|bool|Rolagem automática para o final quando o novo texto aparece. Funciona apenas quando o texto é lido de `stdin`.|
|show_cursor|bool|Exibir cursor do mouse.|
|show_uri|bool|Torne o URI em texto clicável. Links são abertos com o comando xdg-open.|
|uri_color|flag|Cor do texto clicável.|
|lang|flag|Idioma de formatação.|
|listen|bool|Lê os dados a partir de `stdin`.|