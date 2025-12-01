📱 Desafio POO – Modelagem e Diagramação de um Componente iPhone

Este repositório contém a modelagem UML e a implementação em Java do componente iPhone, seguindo o desafio proposto pela DIO – Trilha Java.
O objetivo é representar, através de interfaces e classes, as funcionalidades principais demonstradas no anúncio do primeiro iPhone (2007), incluindo:

Reprodutor Musical

Aparelho Telefônico

Navegador na Internet

🎯 Objetivos do Desafio

✔ Criar um diagrama UML que represente as funcionalidades acima
✔ Implementar as interfaces e a classe iPhone em Java
✔ Organizar o projeto seguindo boas práticas de POO
✔ Submeter o repositório na plataforma da DIO

🧩 Funcionalidades Modeladas
🎵 Reprodutor Musical

tocar()

pausar()

selecionarMusica(String musica)

📞 Aparelho Telefônico

ligar(String numero)

atender()

iniciarCorreioVoz()

🌐 Navegador na Internet

exibirPagina(String url)

adicionarNovaAba()

atualizarPagina()

📊 Diagrama UML (Mermaid)
classDiagram
    direction LR

    class ReprodutorMusical {
        <<interface>>
        +tocar()
        +pausar()
        +selecionarMusica(String musica)
    }

    class AparelhoTelefonico {
        <<interface>>
        +ligar(String numero)
        +atender()
        +iniciarCorreioVoz()
    }

    class NavegadorInternet {
        <<interface>>
        +exibirPagina(String url)
        +adicionarNovaAba()
        +atualizarPagina()
    }

    class iPhone {
        +tocar()
        +pausar()
        +selecionarMusica(String musica)
        +ligar(String numero)
        +atender()
        +iniciarCorreioVoz()
        +exibirPagina(String url)
        +adicionarNovaAba()
        +atualizarPagina()
    }

    iPhone ..|> ReprodutorMusical
    iPhone ..|> AparelhoTelefonico
    iPhone ..|> NavegadorInternet

🛠 Implementação em Java
📁 Estrutura de pastas
src/
 └── br/com/dio/iphone/
       ├── ReprodutorMusical.java
       ├── AparelhoTelefonico.java
       ├── NavegadorInternet.java
       ├── iPhone.java
       └── Main.java   (opcional)

📜 Interfaces
ReprodutorMusical.java
package br.com.dio.iphone;

public interface ReprodutorMusical {
    void tocar();
    void pausar();
    void selecionarMusica(String musica);
}

AparelhoTelefonico.java
package br.com.dio.iphone;

public interface AparelhoTelefonico {
    void ligar(String numero);
    void atender();
    void iniciarCorreioVoz();
}

NavegadorInternet.java
package br.com.dio.iphone;

public interface NavegadorInternet {
    void exibirPagina(String url);
    void adicionarNovaAba();
    void atualizarPagina();
}

📱 Classe iPhone
iPhone.java
package br.com.dio.iphone;

public class iPhone implements ReprodutorMusical, AparelhoTelefonico, NavegadorInternet {

    // --- Reprodutor Musical ---
    @Override
    public void tocar() {
        System.out.println("Reproduzindo música...");
    }

    @Override
    public void pausar() {
        System.out.println("Música pausada.");
    }

    @Override
    public void selecionarMusica(String musica) {
        System.out.println("Selecionando música: " + musica);
    }

    // --- Aparelho Telefônico ---
    @Override
    public void ligar(String numero) {
        System.out.println("Ligando para: " + numero);
    }

    @Override
    public void atender() {
        System.out.println("Atendendo ligação...");
    }

    @Override
    public void iniciarCorreioVoz() {
        System.out.println("Abrindo correio de voz...");
    }

    // --- Navegador Internet ---
    @Override
    public void exibirPagina(String url) {
        System.out.println("Exibindo página: " + url);
    }

    @Override
    public void adicionarNovaAba() {
        System.out.println("Nova aba aberta.");
    }

    @Override
    public void atualizarPagina() {
        System.out.println("Página atualizada.");
    }
}

▶️ Classe de Teste (Opcional)
Main.java
package br.com.dio.iphone;

public class Main {
    public static void main(String[] args) {
        iPhone iphone = new iPhone();

        iphone.selecionarMusica("Billie Jean");
        iphone.tocar();
        iphone.pausar();

        iphone.ligar("1199999-0000");
        iphone.atender();
        iphone.iniciarCorreioVoz();

        iphone.exibirPagina("https://www.apple.com");
        iphone.adicionarNovaAba();
        iphone.atualizarPagina();
    }
}

🚀 Como Executar

Clone o repositório:

git clone https://github.com/seu-usuario/seu-repositorio.git


Abra a pasta no IntelliJ, Eclipse ou VS Code com extensão Java.

Execute a classe Main.

📚 Referência

Vídeo do lançamento do iPhone (2007)
Trecho relevante: 00:15 a 00:55

🏆 Conclusão

Este projeto demonstra uma aplicação prática dos pilares da Programação Orientada a Objetos, utilizando:

Encapsulamento

Abstração

Interfaces

Polimorfismo
