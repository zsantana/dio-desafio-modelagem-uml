### Diagrama UML - iPhone (2007)  
Representação das três funcionalidades principais destacadas por Steve Jobs:  
**Reprodutor Musical + Aparelho Telefônico + Navegador na Internet**

Aqui está o diagrama em **Mermaid** (você pode colar diretamente no Markdown do GitHub, Obsidian, Typora, etc.):

```mermaid
classDiagram
    class iPhone {
    }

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

    iPhone ..|> ReprodutorMusical : implements
    iPhone ..|> AparelhoTelefonico : implements
    iPhone ..|> NavegadorInternet : implements

    note for iPhone "No lançamento de 2007,\no iPhone era apresentado como\ntrês produtos em um:\n• iPod (música)\n• Phone (telefone)\n• Internet communicator"
```

### Explicação da modelagem
- O iPhone de 2007 é modelado como uma única classe `iPhone`.
- As três funcionalidades principais são representadas por **interfaces** (boa prática Java), pois o iPhone “implementa” esses três papéis.
- Usamos a relação de **realização** (`..|>`) entre a classe `iPhone` e as três interfaces.

### Implementação em Java (completa e funcional)

```java
// ReprodutorMusical.java
public interface ReprodutorMusical {
    void tocar();
    void pausar();
    void selecionarMusica(String musica);
}

// AparelhoTelefonico.java
public interface AparelhoTelefonico {
    void ligar(String numero);
    void atender();
    void iniciarCorreioVoz();
}

// NavegadorInternet.java
public interface NavegadorInternet {
    void exibirPagina(String url);
    void adicionarNovaAba();
    void atualizarPagina();
}

// iPhone.java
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
        System.out.println("Selecionando a música: " + musica);
    }

    // --- Aparelho Telefônico ---
    @Override
    public void ligar(String numero) {
        System.out.println("Ligando para " + numero + "...");
    }

    @Override
    public void atender() {
        System.out.println("Atendendo chamada...");
    }

    @Override
    public void iniciarCorreioVoz() {
        System.out.println("Correio de voz iniciado.");
    }

    // --- Navegador Internet ---
    @Override
    public void exibirPagina(String url) {
        System.out.println("Exibindo página: " + url);
    }

    @Override
    public void adicionarNovaAba() {
        System.out.println("Nova aba adicionada.");
    }

    @Override
    public void atualizarPagina() {
        System.out.println("Página atualizada.");
    }

    // Método main para teste rápido
    public static void main(String[] args) {
        iPhone meuIphone = new iPhone();

        System.out.println("=== Testando Reprodutor Musical ===");
        meuIphone.selecionarMusica("Bohemian Rhapsody - Queen");
        meuIphone.tocar();
        meuIphone.pausar();

        System.out.println("\n=== Testando Telefone ===");
        meuIphone.ligar("11 99999-8888");
        meuIphone.atender();
        meuIphone.iniciarCorreioVoz();

        System.out.println("\n=== Testando Navegador ===");
        meuIphone.exibirPagina("https://www.apple.com");
        meuIphone.adicionarNovaAba();
        meuIphone.atualizarPagina();
    }
}
```

### Resultado da execução (saída esperada)

```
=== Testando Reprodutor Musical ===
Selecionando a música: Bohemian Rhapsody - Queen
Reproduzindo música...
Música pausada.

=== Testando Telefone ===
Ligando para 11 99999-8888...
Atendendo chamada...
Correio de voz iniciado.

=== Testando Navegador ===
Exibindo página: https://www.apple.com
Nova aba adicionada.
Página atualizada.
```

Pronto! Você tem agora:
- Um diagrama UML limpo e fiel ao contexto do lançamento de 2007
- Código Java 100% funcional e orientado a interfaces
- Tudo pronto para entregar como desafio concluído

Boa sorte e divirta-se codando o “revolucionário” iPhone de 2007! 🚀📱
