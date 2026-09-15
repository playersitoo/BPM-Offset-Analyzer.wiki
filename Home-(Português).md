# BPM & Offset Analyzer — Manual do Usuário

Bem-vindo à documentação oficial do **BPM & Offset Analyzer**, uma ferramenta modular de análise de áudio projetada especificamente para otimizar o fluxo de trabalho dos mappers do osu!.

---

## Índice

1. **[Introdução e Recursos](#introdução-e-recursos)**
2. **[Guia de Instalação e Primeiro Uso](#guia-de-instalação-e-primeiro-uso)**
3. **[Como Funciona a Análise](#como-funciona-a-análise)**
4. **[Manual Passo a Passo](#manual-passo-a-passo)**
5. **[Perguntas Frequentes e Suporte](#perguntas-frequentes-e-suporte)**

---

## 1. Introdução e Recursos
Este aplicativo automatiza a detecção de mudanças de BPM e offsets diretamente de arquivos de áudio, permitindo que os criadores de mapas economizem tempo na sincronização rítmica.

* **Interface Intuitiva:** Projetada sob um tema escuro minimalista.
* **Processamento Local:** Toda a análise é realizada localmente no seu PC usando scripts otimizados em Python.
* **Compatibilidade:** Projetada para se integrar perfeitamente aos requisitos de mapeamento do osu!.

---

## 2. Guia de Instalação e Primeiro Uso
1. Vá para a seção **Releases** do repositório e baixe o arquivo compactado `.zip` correspondente à versão Alpha.
2. Extraia o arquivo para qualquer local de sua preferência.
3. Abra a pasta resultante e procure o arquivo executável (`main.exe`) dentro da pasta `main/`.
4. Consulte o arquivo `README.txt` incluído na raiz do pacote se precisar de referências rápidas em diferentes idiomas.

---

## 3. Como Funciona a Análise
O motor do aplicativo examina os transientes de áudio e a densidade espectral para estimar as batidas principais e as variações de andamento, gerando uma lista detalhada de offsets e batidas por minuto (BPM).

---

## 4. Manual Passo a Passo
1. **Inicie o aplicativo** executando o arquivo principal.
2. **Carregue o arquivo de áudio** da música que deseja analisar.
3. **Execute a análise** e aguarde o sistema processar as métricas.
4. **revise a lista de resultados** gerada na tela com as mudanças de BPM e seus respectivos horários exatos.

---

## 5. Perguntas Frequentes e Suporte
* **O que devo fazer se a análise divergir ligeiramente do ritmo?** *(Seção de ajuste manual em breve)*.
* **Onde relatar bugs?** Você pode abrir um *Issue* diretamente no repositório do projeto no GitHub.