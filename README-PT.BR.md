<p align="center">
  <a href="https://contatocaiomenin.netlify.app">
    <img src="assets/menin-logo.png" alt="Menin Logo" width="100%" />
  </a>
</p>

---

# Projeto Pessoal — Árvore de Natal 3D 🎄
### HTML • CSS • JavaScript • Three.js

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-conclu%C3%ADdo-green">
  <img alt="Tipo" src="https://img.shields.io/badge/tipo-pessoal-blue">
</p>

---

## ℹ️ Visão Geral do Projeto

### 📝 Resumo
Projeto de **renderização 3D no navegador** utilizando **Three.js**, que apresenta uma árvore de Natal interativa.  
Os enfeites são carregados dinamicamente a partir de um arquivo `bolinhas.json`, onde cada item define uma posição tridimensional (`x`, `y`, `z`).  
A cena inclui iluminação realista, materiais físicos, estrela com efeito de brilho, partículas de neve, presentes posicionados sob a árvore e um contador regressivo para o Natal.

### 🎯 Objetivo
Demonstrar conhecimentos em **Three.js**, **WebGL** e **JavaScript moderno**, abordando conceitos como:
- Criação e organização de cenas 3D
- Iluminação e materiais físicos
- Animação e efeitos visuais
- Carregamento de dados externos (JSON)
- Estruturação de código para projetos gráficos no browser

---

### 🕹️ Funcionalidades Implementadas
- Leitura de dados a partir de `bolinhas.json` e criação de enfeites 3D (`SphereGeometry`, raio `0.1`)
- Materiais com `emissive`, `metalness` e `roughness`, com efeito de pulsação luminosa
- Estrela no topo da árvore com geometria extrudada e sprite de glow
- Sistema de neve com **400 partículas** e blending aditivo
- Presentes posicionados sob a árvore (caixas com fitas)
- Controle de câmera com `OrbitControls` e suavização (damping)
- Layout responsivo com ajuste automático de viewport
- Sistema base de física (gravidade e ancoragem), pronto para extensão

---

### ⚡️ Tecnologias Utilizadas
- **Three.js** (via importmap) — versão **0.152.2**
- **WebGL**
- **JavaScript (ES Modules)**
- HTML5 / CSS3

---

### 🔧 Ambiente de Desenvolvimento
- Editor: Visual Studio Code
- Navegadores testados: OperaGX, Chrome, Firefox
- É necessário servir os arquivos via HTTP para que o `fetch` funcione corretamente  
  (ex.: extensão **Live Server**).

---

### 🎓 Observações Técnicas
- **Enfeites (Ornaments)**
  - Geometria: `THREE.SphereGeometry(0.1, 16, 16)`
  - Material: `MeshStandardMaterial` com propriedades físicas
  - Cores iniciais selecionadas aleatoriamente a partir de uma paleta definida no código
  - Posições controladas exclusivamente pelo arquivo `bolinhas.json`
- **Neve**
  - 400 partículas com textura radial gerada via canvas
- **Contador**
  - Contagem regressiva configurada para `2025-12-25T00:00:00`
- **Sistema de Física**
  - Estrutura base com `physicsObjects`, vetor de gravidade e lógica de ancoragem
  - Nenhum objeto utiliza física por padrão; o sistema está preparado para expansão

---

### 🚀 Como Executar
1. Clone o repositório ou copie os arquivos para sua máquina.
2. Abra a pasta no Visual Studio Code.
3. Sirva os arquivos via HTTP (ex.: Live Server).
4. Acesse `http://localhost:5500` no navegador.

> 💡 Para ajustar a posição dos enfeites, edite o arquivo `bolinhas.json`  
Cada item deve conter valores numéricos `x`, `y` e `z`. Após salvar, recarregue a página.

---

## 📂 Estrutura do Repositório

```
projeto-natal/
├── assets/               # Imagens e recursos estáticos
│   └── menin-logo.png
├── index.html            # Página principal (cena, animações e lógica)
├── bolinhas.json         # Coordenadas dos enfeites { x, y, z }
├── README.md             # Documentação do projeto (EN)
├── README-PT-BR.md       # Documentação do projeto (PT-BR)
```

---

## 📋 Licença
Projeto livre para estudo, aprendizado e experimentação.

---