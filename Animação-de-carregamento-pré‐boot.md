### **Animação de Carregamento Customizada (system/core/healthd/)**

#### **healthd_draw.h**
Arquivo header que define a interface para desenho na tela de carregamento:

- Classe `HealthdDraw` que gerencia renderização no framebuffer
- Métodos para desenho de componentes da interface
- Integração com biblioteca Minui para gráficos de baixo nível
- Suporte a rotação de tela para dispositivos dobráveis

#### **healthd_draw.cpp**
Implementação completa da animação de carregamento com elementos customizados:

##### **Método `draw_header()`**
Desenha o cabeçalho "DevTITANS" no topo da tela:
- Texto: "DevTITANS"
- Posição: 20px + altura da fonte, no topo da tela
- Cor: Verde esmeralda (R:0, G:179, B:13, A:255)
- Altura: Centralizado horizontalmente

```cpp
void HealthdDraw::draw_header(const animation* anim) {
    // Header "DevTITANS" em verde esmeralda
    gr_color(0, 179, 13, 255);
    draw_text(percent_field.font, x, y, header_text.c_str());
}
```

##### **Método `draw_subheader()`**
Desenha subcabeçalho com informações da versão:
- Texto: "$ 2025/1 @"
- Posição: Imediatamente abaixo do header
- Cor: Vermelha Rubi (185, 30, 60)
- Indica versão/release do projeto

```cpp
void HealthdDraw::draw_subheader(const animation* anim) {
    std::string subheader_text = base::StringPrintf("$ 2025/1 @");
    gr_color(185, 30, 60, 255);
}
```

##### **Método `draw_version()`**
Desenha informações da versão do projeto no rodapé da tela:
- Texto: "v2.7.3-final" (ou versão configurada)
- Posição: Rodapé da tela (parte inferior)
- Cor: Azul Safira (20, 90, 200)
- Proporciona identificação visual do build/versão em uso

```cpp
void HealthdDraw::draw_version(const animation* anim) {
    std::string version_text = base::StringPrintf("v2.7.3-final");
    gr_color(20, 90, 200, 255);
    // Posiciona no rodapé da tela
}
```

## 🔤 Customização Avançada da Fonte (GRFont)

### Descobertas Técnicas Importantes

A customização da fonte para renderização no framebuffer exigiu trabalho manual e detalhado para atender aos requisitos específicos do AOSP/Lineage OS:

#### **1. Formato Esperado pelo GRFont (2 Linhas ASCII)**

A biblioteca Minui do AOSP espera um formato específico de arquivo de fonte chamado **GRFont**, que consiste em:
- **Primeira linha**: Metadados em formato ASCII com informações de largura e altura dos caracteres
- **Segunda linha**: Dados binários da imagem de bitmap contendo os glifos (caracteres)

Exemplo da estrutura:
```
GRFont header (width, height, char_width, char_height)
Binary bitmap data (imagem PNG/RAW com todos os caracteres)
```

#### **2. Resolução do Moto G100**

Após análise comparativa das opções de DPI no vendor do Lineage OS:

| Qualificador de densidade | DPI | Arquivo no Vendor | Status |
|-----|-----------|------------------|--------|
| **hdpi** | 240 | `hdpi/percent_font.png` | ❌ Muito pequeno |
| **xhdpi** | 320 | `xhdpi/percent_font.png` | ❌ Inadequado |
| **xxhdpi** | 480 | `xxhdpi/percent_font.png` | ✅ **UTILIZADO** |
| **xxxhdpi** | 640 | `xxxhdpi/percent_font.png` | ❌ Muito grande |

O Moto G100 opera na densidade **xxhdpi (480 dpi)**, fornecendo resolução adequada para renderizar texto de alta qualidade durante a animação de carregamento.

**Comando para verificar DPI do device:**
```bash
adb shell wm density
# Output esperado: Physical density: 480
```

#### **3. Processo de Customização Manual com GIMP**

O arquivo `percent_font.png` foi customizado manualmente usando GIMP para:

1. **Criar layout de caracteres**: Organizar todos os caracteres (0-9, %, etc.) em uma grid
2. **Definir dimensões precisas**: A partir dos poucos caracteres originais, mapear espaço para outros caracteres ASCII (símbolos e alfabeto maísculo e minúsculo)
3. **Aplicar fontes visuais**: 
   - Fonte primária: **04b_30** (bitmap clássica do AOSP)
   - Fonte secundária: **MineDings** (símbolos especiais)
4. **Otimizar para framebuffer**:
   - Converter para RGB conforme esperado pelo minui, pois ARGB não é reconhecido
   - Garantir contraste máximo (branco sobre preto ou vice-versa)
   - Validar ausência de artefatos de compressão (PNG lossless)

**Passos técnicos no GIMP:**
```
1. Arquivo → Novo (xxhdpi, RGB)
2. Importar fontes 04b_30 e MineDings
3. Exibir grid que que perfeitamente engloba todos os caracteres com mesma margem
3.1 (Opcional) Adicionar duas linhas guias horizontais a 25% e 75% de altura
4. Renderizar textos para células específicas
5. Mesclar camadas
6. Exportar como PNG (sem compressão/interlace)
7. Validar tamanho final (deve ter exatamente as dimensões esperadas, neste caso 6912x522 pixels)
```

#### **4. Validação Final da Fonte Customizada**

Antes de usar a fonte no build, foram realizadas validações:

```bash
# Verificar dimensões da imagem
file vendor/lineage/charger/xxhdpi/percent_font.png
# Output: 6912x522 pixels, 8-bit/color RGB

# Verificar se arquivo é válido PNG
pngcheck -v vendor/lineage/charger/xxhdpi/percent_font.png
```

#### **5. Relacionamento com healthd_draw.cpp**

No código C++, a fonte é carregada assim:

```cpp
if (!anim->text_percent.font_file.empty() &&
    (res = gr_init_font(anim->text_percent.font_file.c_str(), 
                        &anim->text_percent.font)) < 0) {
    LOGE("Could not load percent font (%d)\n", res);
}
```

O arquivo PNG customizado é referenciado como `anim->text_percent.font_file` e carregado pela função `gr_init_font()` do Minui, que:
1. Lê o header GRFont da primeira linha
2. Decodifica o bitmap PNG
3. Cria estrutura GRFont com mapa de caracteres
4. Permite renderização via `gr_text(font, x, y, str, ...)`
