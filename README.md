# 🌀 Chaotic TCG - Card Image Downloader

> "Procurando uma API com todas as cartas e detalhes do Chaotic? Eu também estava. Então, resolvi criar essa solução."

Este projeto em JavaScript foi feito para baixar automaticamente as **imagens das cartas do Chaotic TCG** com base nos dados em `.json` que resgatei da comunidade. Se você curte organização e quer manter sua coleção em ordem, isso aqui vai te ajudar.

## 📁 O que esse projeto faz?

- Fornece os **arquivos `.json`** com os dados das cartas (criaturas, mugic, ataques, etc.).
- Cria automaticamente pastas organizadas por:
  - **Set**
  - **Tribo**
  - **Raridade**
- Baixa imagens disponíveis em diferentes formatos:
  - `ic`: imagem padrão
  - `if`: arte completa (full art)
  - `ia`: arte alternativa
- Renomeia e salva as imagens com o nome da carta + atributos.

## 📦 Como funciona?

1. Clone este repositório, caso não deseje o padrão que implementei.
2. Escolha o arquivo `.json` (ex: `creatures.json`).
3. Execute o script para baixar todas as imagens.
4. As imagens serão salvas organizadamente em `/downloads`.

### 💡 Exemplo de estrutura:

```
downloads/
└── DOP/
    └── OverWorld/
        └── Common/
            ├── Arias - ic.png
            ├── Arias - if.jpeg
            └── Arias - ia.png

```

## 🛠️ Manual de Uso

### 📂 Estrutura esperada

Você dentro do projeto é necessário que tenha os arquivos `.json` que deseja usar para baixar as imagens.

### 📥 Para usar

1. **Escolha o JSON**:

   Coloque o arquivo `creatures.json`, `mugic.json`, `battlegear.json`, etc. dentro da pasta apropriada do projeto.

2. **Edite o script**:

   Abra o arquivo JavaScript principal e altere **as seguintes partes**:

   - **Nome do JSON a ser lido**
     Altere isso para o nome do arquivo que quer baixar:
     ```jsx
     const DATA_PATH = "./chaotic_locations.json"; // ou o json que desejar
     ```
   - **Se Nome da pasta dos downloads**
     ```jsx
     const BASE_DIR = "./downloads/locations"; //É altamente recomendad alterar o nome da pasta de acordo com o json, não seja igual eu e deixe tudo no creature :D
     ```
   - **Padrão de nome das imagens**
     Se quiser mudar o formato dos nomes das imagens ou pastas:
     ```jsx
     const imageName = `${nome} - ${set} - ${tribe} - ${rarity} - ${type}.ext`; // Edite como preferir
     ```

3. **Execute o script** (Node.js):

   ```bash
   node baixar-imagens.js

   ```

4. **Pronto!**

   As imagens serão salvas automaticamente organizadas em pastas por **Set**, **Tribo**, e **Raridade**.

### ⚠️ Notas

- Para **Battlegear** e **Attacks** a estrutura de dados original **não tem tribo definida**, então por _preguiça_ mesmo, eles vão cair como `"Unknown Tribe"` 😅
  (mas sinta-se livre pra adaptar isso se quiser melhorar o script)

## 📚 Fonte dos dados

Os dados das cartas e imagens foram coletados da comunidade em:

- https://chaoticbackup.github.io/collection/

O intuito aqui é preservar o conteúdo e facilitar o acesso para fãs e desenvolvedores.
