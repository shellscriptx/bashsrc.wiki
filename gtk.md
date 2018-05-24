### Biblioteca: [gtk.sh](https://github.com/shellscriptx/bashsrc/blob/master/src/gtk.sh)
***
### Descrição:

Implementa funções que utilizam a ferramenta (yad) na criação de GUI (gtk+).

***

|Dependência|Descrição|
|-|-|
|yad (0.38.0 ou superior)|Caixas de diálogo do GTK+ em shell scripts|

***
|Tipo|
|-|
|[gtk_widget_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_t)|
|[gtk_widget_column_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_column_t)|
|[gtk_widget_button_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_button_t)|
|[gtk_widget_bar_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_bar_t)|
|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|
|[gtk_calendar_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_calendar_t)|
|[gtk_color_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_color_t)|
|[gtk_dnd_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_dnd_t)|
|[gtk_entry_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_entry_t)|
|[gtk_file_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_file_t)|
|[gtk_font_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_font_t)|
|[gtk_form_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_form_t)|
|[gtk_icons_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_icons_t)|
|gtk_list_t|
|gtk_multi_progress_t|
|gtk_picture_t|
|gtk_print_t|
|gtk_progress_t|
|gtk_scale_t|
|gtk_text_info_t|
***

## struct gtk_widget_t

A estrutura `gtk_widget_t` é constituída por um conjunto de propriedades que implementam múltiplos objetos e definem suas características. Tais como: tipo, etiqueta, ícone, código de retorno, valor e etc. Tal objeto é incorporado ao formulário principal.
 
|Membro|Tipo|Descrição|
|-|-|-|
|type|flag|Tipo do objeto. (flags: `gtk_button`, `gtk_passwordbox`, `gtk_spin_button`, `gtk_entry`, `gtk_readonlybox`, `gtk_checkbox`, `gtk_combobox`, `gtk_combobox_edit`, `gtk_entry_complete`, `gtk_file_select`, `gtk_files_select`, `gtk_file_create`, `gtk_dir_select`, `gtk_dir_create`, `gtk_font_button`, `gtk_date_button`, `gtk_scale_button`, `gtk_color_button`, `gtk_toogle_button`, `gtk_label`, `gtk_textbox`)|
|label|str|Texto a ser exibido no objeto.|
|icon|str|Ìcone|
|tooltip|str|Dica apresentada sobre a ferramenta.|
|id|uint|Código de retorno do objeto. (somente: `gtk_button`)|
|value|str|Valor ou parâmetro suportado pelo objeto.|
|exec|str|Comando associado a um evento (somente: `gtk_button`)|
|callback|uint|Número do campo que irá receber o retorno de `exec`|
|widget_call|var|Objeto GTK válido. Chama o objeto apontado por `var`. (somente: `gtk_button`)|

***
## struct gtk_widget_column_t

A estrutura `gtk_widget_column_t` contém o tipo e o título da coluna a ser criada.

|Membro|Tipo|Descrição
|-|-|-|
|type|flag|Tipo da coluna. (flags: `gtk_widget_column_text`, `gtk_widget_column_number`, `gtk_widget_column_size`, `gtk_widget_column_float`, `gtk_widget_column_checkbox`, `gtk_widget_column_radiobox`, `gtk_widget_column_progressbar`, `gtk_widget_column_hide`, `gtk_widget_column_tooltip`)|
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
***
## struct gtk_widget_bar_t

A estrutura `gtk_widget_bar_t` define o tipo e o texto da barra de progresso em execução.

|Membro|Tipo|Descrição|
|-|-|-|
|type|flag|Tipo da barra de progresso. (flags: `gtk_widget_bar_normal`, `gtk_widget_bar_reverse`)|
|label|str|Etiqueta.|
***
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
|button|[gtk_widget_button_t[]](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_button_t)|Array do objeto que contém a estrutura do botão.|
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
***
## struct gtk_dnd_t

Caixa de diálogo drag-n-drop.

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|tooltip|bool|Dica de ferramenta. (Utilizar a opção `[gtk_object].window.text`)|
|command|str|Executar comando.|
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
***
## struct gtk_file_t

Caixa diálogo de seleção de arquivo.

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|filename|str|Nome do arquivo.|
|multiple|bool|Selecionar múltiplos arquivos.| 
|directory|bool|Somente diretório.|
|save|bool|Ativar modo de salar.|
|separator|str|Delimitador de saída.|
|quoted_output|bool|Ativa quote shell de saída.|
|confirm_overwrite|str|Texto de confirmação se o arquivo já existe.|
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
***
## struct gtk_form_t

Caixa de diálogo tipo formulário.

|Membro|Tipo|Descrição|
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|widget|[gtk_widget_t[]](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_t)|Array widget a ser incorporado.|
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
***
## struct gtk_list_t

Caixa de diálogo do tipo lista.

|Membro|Tipo||
|-|-|-|
|window|[gtk_window_t](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_window_t)|Definições gerais da janela.|
|[columns]|[gtk_widget_column_t[]](https://github.com/shellscriptx/bashsrc/wiki/gtk#struct-gtk_widget_column_t)|Objeto contendo as propriedades da coluna.|
|checklist|bool||
|radiolist|bool||
|no_headers|bool||
|no_click|bool||
|no_rules_hint|bool||
|grid_lines|flag||
|print_all|bool||
|editable_cols|str||
|wrap_width|uint||
|wrap_cols|str||
|ellipsize|flag||
|ellipsize_cols|str||
|print_column|uint||
|hide_column|uint||
|expand_column|uint||
|search_column|uint||
|tooltip_column|uint||
|sep_column|uint||
|sep_value|str||
|limit|uint||
|dclick_action|str||
|select_action|str||
|add_action|str||
|regex_search|str||
|no_selection|bool||
|value|str||
