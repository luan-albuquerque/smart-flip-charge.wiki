* A proposta consistiu em implementar variações de cor no indicador de carregamento utilizando valores RGB para representar diferentes faixas de nível de bateria. O principal desafio foi localizar a camada responsável pelo gerenciamento do estado de carregamento e identificar o ponto exato do pipeline onde a lógica de mapeamento dos níveis para códigos RGB deveria ser aplicada. Após o mapeamento da arquitetura, a implementação foi realizada e submetida a testes para validar se a função estava sendo corretamente invocada e se os eventos de atualização visual, baseados nos valores RGB, estavam sendo propagados conforme esperado.

---


![Image](https://github.com/user-attachments/assets/8dd984e6-bc64-4fee-bc87-be2885c52cad)

A integração foi bem sucedida, essa é a parte do código correspondente a função: 
cor 🔴 Vermelho

void test_14_percent() {
    animation anim;
    anim.cur_level = 14;
    
    // CÁLCULO:
    // t = (14 - 0) / 15 = 0.933
    // R: 255
    // G: 0 + 69*0.933 = 64
    // B: 0
    
    // VERIFICAÇÕES:
    // ✅ Cor: RGB(255, 64, 0) - Quase laranja
    // ✅ Próximo do ponto de transição (15%)

}

---

![Image](https://github.com/user-attachments/assets/4c9f26f2-56a4-48ca-b868-cefdb2491949)

A integração foi bem sucedida, essa é a parte do código correspondente a função:
cor 🟠 Laranja-Avermelhado.

void test_29_percent() {
    animation anim;
    anim.cur_level = 29;
    
    // CÁLCULO:
    // t = (29 - 15) / 15 = 0.933
    // R: 255
    // G: 69 + 71*0.933 = 135
    // B: 0
    
    // VERIFICAÇÕES:
    // ✅ Cor: RGB(255, 135, 0) - Quase laranja escuro
}

---