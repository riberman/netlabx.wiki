### Json de Equipamentos
No projeto o arquivo devices.conf serve para configuração básica dos equipamentos exibidos no menu da ferramenta, com isso para editar essa configuração básica o JSON segue o seguinte padrão.  

Cada equipamento diferente é adicionado dentro do array **screen-elements**  
a imagem abaixo ilustra a configuração:  
  
![MnlVlqjkzbdU](https://user-images.githubusercontent.com/19822650/206930394-c7e4b071-4a7b-4b81-bec6-8af3371a8e1f.png)  
  
### Pasta icons
A pasta icon serve para adicionar todas as imagens utilizadas na ferramenta, caso necessário adicionar equipamentos e ilustrações diferentes, basta adicionalas na pasta **icons** e chamar o seu respectivo arquivo na configuração do devices.conf  

### Descritivo do arquivo de configuração

**id:** Numeração para iteração e diferenciação de cada equipamento, necessáriamente deve ser diferente para cada quipamento.  
**logo:** Caminho para o icone do equipamento a ser exibido no menu e no laboratório.  
**name:** O nome para descrever o equipamento dentro da ferramenta.  
**script-on:** O script a ser executado ao ligar o euipamento.  
**script-off:** O script a ser executado para o desligamento do equipamento.  
**script-open:** O script a ser executado ao abrir o equipamento utilizando o botão console ou interface.  
**script-config:** O script a ser executado após salvar a configuração.  
**script-close:** O script a ser executado ao fechar o equipamento.  
**script-extra:** O script a ser executado na opção extra do equipamento.  

_Para quebra de linha no script é necessário utilizar ";" e para utilizar o nome de identificação do equipamento no terminal utilizar o texto "DEVICEID"._