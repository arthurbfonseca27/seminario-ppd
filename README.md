# Ray Tracer Interativo com SDL2

## Compilação

### Requisitos
- GCC (C99 ou superior)
- SDL2 (development libraries)

### Instalar SDL2 no Ubuntu/Debian
```bash
sudo apt-get install libsdl2-dev
```

### Compilar
```bash
gcc -std=c99 -O2 -o rayview rayview.c -lm `sdl2-config --cflags --libs`
```

### Executar
```bash
./rayview
```

## Controles

### Movimento da Câmera
- **W** - Mover para frente
- **S** - Mover para trás
- **A** - Mover para esquerda
- **D** - Mover para direita
- **Q** - Mover para baixo
- **E** - Mover para cima

### Rotação da Câmera
- **Setas direcionais** - Rotacionar com teclado
- **Mouse** - Clique uma vez para capturar o mouse, depois movimente para olhar ao redor
- **Clique novamente** - Liberar o mouse

### Outros
- **ESC** - Sair do programa

## Descrição

Este é um ray tracer em tempo real implementado em C puro com SDL2. A cena contém:

- **Esfera vermelha** - Esfera opaca refletiva
- **Esfera de vidro** - Esfera transparente e refletiva
- **Esfera azul** - Esfera metálica
- **Chão verde** - Plano representado por esfera gigante
- **Luz amarela** - Fonte de luz quente
- **Luz azul** - Fonte de luz fria

O programa renderiza a cena completa a cada frame usando ray tracing recursivo, incluindo:
- Reflexões
- Refrações (vidro)
- Sombras
- Iluminação difusa
- Efeito Fresnel

## Notas de Performance

O ray tracing é computacionalmente intensivo. Em CPUs modernas, você deve conseguir alguns frames por segundo. Para melhor performance:
- Reduza a resolução (modifique `WIDTH` e `HEIGHT` no código)
- Reduza `MAX_RAY_DEPTH` para menos reflexões/refrações
- Compile com `-O3` para otimização máxima


