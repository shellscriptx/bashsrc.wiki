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
|gtk_window_t|
|gtk_calendar_t|
|gtk_color_t|
|gtk_dnd_t|
|gtk_entry_t|
|gtk_file_t|
|gtk_font_t|
|gtk_form_t|
|gtk_icons_t|
|gtk_list_t|
|gtk_multi_progress_t|
|gtk_picture_t|
|gtk_print_t|
|gtk_progress_t|
|gtk_scale_t|
|gtk_text_info_t|
***

## struct gtk_widget_t

|Membro|Tipo|Descrição|
|-|-|-|
|type|flag|Nome do objeto a ser incorporado. Veja: [gtk_widget_flag](https://github.com/shellscriptx/bashsrc/wiki/gtk#gtk_widget_flag)|
|label|str|Texto a ser exibido no objeto.|
|icon|str|Ìcone|
|tooltip|str|Dica apresentada sobre a ferramenta.|
|id|uint|Código de retorno do objeto. (somente: gtk_button)|
|value|str|Valor ou parâmetro suportado pelo objeto.|
|exec|str|Comando associado a um evento (somente: gtk_button)|
|callback|uint|Número do campo que irá receber o retorno de `exec`|

#### gtk_widget_flag

|flag|
|-|
|gtk_button|
|gtk_passwordbox|
|gtk_spin_button|
|gtk_entry|
|gtk_readonlybox|
|gtk_checkbox|
|gtk_combobox|
|gtk_combobox_edit|
|gtk_entry_complete|
|gtk_file_select|
|gtk_files_select|
|gtk_file_create|
|gtk_dir_select|
|gtk_dir_create|
|gtk_font_button|
|gtk_date_button|
|gtk_scale_button|
|gtk_color_button|
|gtk_toogle_button|
|gtk_label|
|gtk_textbox|

***
## struct gtk_widget_column_t

|Membro|Tipo|Descrição
|-|-|-|
|type|flag|Tipo da coluna. Veja: [gtk_widget_column_flag](https://github.com/shellscriptx/bashsrc/wiki/gtk#gtk_widget_column_flag).|
|label|str|Título da coluna.|

#### gtk_widget_column_flag

|flag|
|-|
|gtk_widget_column_text|
|gtk_widget_column_number|
|gtk_widget_column_size|
|gtk_widget_column_float|
|gtk_widget_column_checkbox|
|gtk_widget_column_radiobox|
|gtk_widget_column_progressbar|
|gtk_widget_column_hide|
|gtk_widget_column_tooltip|

***
## struct gtk_widget_button_t

|Membro|Tipo|Descrição|
|-|-|-|
|label|str|Etiqueta.|
|tooltip|str|Dica de ferramenta|
|icon|str|Ícone|
|id|uint|Código de retorno|
***
## struct gtk_widget_bar_t

|Membro|Tipo|Descrição|
|-|-|-|
|type|flag|Tipo da barra de progresso. Veja: [gtk_widget_bar_flag](https://github.com/shellscriptx/bashsrc/wiki/gtk#gtk_widget_bar_flag)|
|label|str|Etiqueta.|

#### gtk_widget_bar_flag

|Flag|
|-|
|gtk_widget_bar_normal|
|gtk_widget_bar_reverse|
|gtk_widget_bar_pulse|
***