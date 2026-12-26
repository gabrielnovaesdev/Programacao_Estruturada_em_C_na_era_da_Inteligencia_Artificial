<div align="center">

<img src=".github/readme/banner.svg" alt="Monitor em C: cinco temperaturas, média e alerta" width="100%">

<br>

<p>Programa em C que lê <b>cinco temperaturas</b>, calcula a média, avisa quando passa do limite e grava um relatório. Com versão web.</p>

<a href="https://gabrielnovaesdev.github.io/Programacao_Estruturada_em_C_na_era_da_Inteligencia_Artificial/"><img src="https://img.shields.io/badge/ver_ao_vivo-gabrielnovaesdev.github.io-38c6f4?style=for-the-badge&labelColor=0b0b0c" alt="Ver ao vivo"></a>

<img src="https://img.shields.io/badge/C-C11-1a1a1c?style=for-the-badge&labelColor=0b0b0c&logo=c&logoColor=38c6f4" alt="C C11">
<img src="https://img.shields.io/badge/GCC-1a1a1c?style=for-the-badge&logo=gnu&logoColor=38c6f4" alt="GCC">
<img src="https://img.shields.io/badge/HTML5-1a1a1c?style=for-the-badge&logo=html5&logoColor=38c6f4" alt="HTML5">
<img src="https://img.shields.io/badge/GitHub_Pages-1a1a1c?style=for-the-badge&logo=githubpages&logoColor=38c6f4" alt="GitHub Pages">

<br>

<sub>

**[Sobre](#-sobre)** &nbsp;·&nbsp; **[A regra do alerta](#-a-regra-do-alerta)** &nbsp;·&nbsp; **[Compilando e rodando](#-compilando-e-rodando)** &nbsp;·&nbsp; **[Exemplo](#-exemplo)** &nbsp;·&nbsp; **[Estrutura](#-estrutura)**

</sub>

</div>

<br>

<a href="https://gabrielnovaesdev.github.io/Programacao_Estruturada_em_C_na_era_da_Inteligencia_Artificial/"><img src=".github/readme/preview.webp" alt="Versão web do monitoramento, com cinco temperaturas e o botão de calcular" width="100%"></a>

<br>

## ◆ Sobre

Atividade da disciplina de **Programação Estruturada em C na era da Inteligência Artificial**. O programa pede o nome de um equipamento e cinco temperaturas, calcula a média, diz se a situação é **NORMAL** ou **ALERTA** e grava o resultado em um arquivo.

A mesma regra também roda em uma [versão web](https://gabrielnovaesdev.github.io/Programacao_Estruturada_em_C_na_era_da_Inteligencia_Artificial/), para testar sem compilar nada.

## ◆ A regra do alerta

> Se **alguma** temperatura for **maior que 35**, a situação é ALERTA. Exatamente 35 conta como NORMAL.

## ◆ Compilando e rodando

```bash
gcc -std=c11 -Wall -Wextra -pedantic monitoramento.c -o monitoramento
./monitoramento        # no Windows: .\monitoramento.exe
```

## ◆ Exemplo

Entrada: `Sensor02` e as temperaturas 20, 22, 25, 30 e 35.

```text
--- RELATORIO ---
Equipamento: Sensor02
Media: 26.40 graus C
Situacao: NORMAL
Relatorio salvo com sucesso!
```

Cada execução acrescenta uma linha ao `relatorio.txt`, no formato `nome;média;situação`.

## ◆ Estrutura

| Arquivo | O que é |
| --- | --- |
| `monitoramento.c` | O programa em C |
| `index.html` | A versão web, publicada no GitHub Pages |
| `relatorio_exemplo.txt` | Exemplo do arquivo gerado |
| `APS_Programacao_Estruturada_Prints_GitHub.pdf` | Prints e explicações da atividade, com dados pessoais ocultados |

<br>

---

<div align="center">

<sub>Feito por <a href="https://github.com/gabrielnovaesdev"><b>Gabriel Novaes</b></a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/gabrielnovaesdev">LinkedIn</a> &nbsp;·&nbsp; <a href="https://www.instagram.com/gb__novaes/">Instagram</a> &nbsp;·&nbsp; <a href="https://gabrielnovaesdev.vercel.app/">Portfólio</a></sub>

</div>
