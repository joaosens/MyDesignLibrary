# Noise Texture — Magic UI

## O que é / Quando usar
Camada SVG de ruído fractal por `feTurbulence`, dessaturação e controle de contraste. A SVG cobre o contêiner; use dentro de um pai `relative`, com conteúdo sobreposto em camada superior.

## Dependências necessárias
Instalação: `npx shadcn@latest add @magicui/noise-texture`. Requer React e helper `cn` de `@/lib/utils` (geralmente `clsx` e `tailwind-merge`).

## Código do Componente
Caminho recomendado: `components/ui/noise-texture.tsx`

```tsx
"use client"
import { useId, type ComponentProps } from "react"
import { cn } from "@/lib/utils"
export interface NoiseTextureProps extends ComponentProps<"svg"> { className?: string; frequency?: number; octaves?: number; slope?: number; noiseOpacity?: number }
export const NoiseTexture = ({className,frequency=0.4,octaves=6,slope=0.15,noiseOpacity=0.6,...props}:NoiseTextureProps) => {
 const filterId=useId()
 return <svg className={cn("pointer-events-none absolute inset-0 z-0 size-full opacity-50 select-none dark:opacity-[0.75]",className)} xmlns="http://www.w3.org/2000/svg" {...props}>
  <filter id={filterId}><feTurbulence type="fractalNoise" baseFrequency={frequency} numOctaves={octaves} stitchTiles="stitch"/><feColorMatrix type="saturate" values="0"/><feComponentTransfer><feFuncR type="linear" slope={slope}/><feFuncG type="linear" slope={slope}/><feFuncB type="linear" slope={slope}/></feComponentTransfer></filter>
  <rect width="100%" height="100%" filter={`url(#${filterId})`} opacity={noiseOpacity}/>
 </svg>
}
```

## Exemplo de Uso
```tsx
import { NoiseTexture } from "@/components/ui/noise-texture"
export function Panel(){return <div className="relative h-64 overflow-hidden rounded-lg border"><NoiseTexture/><div className="relative z-10 p-6">Conteúdo</div></div>}
```

## Props e Configurações
| Prop | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| className | string | Não | Classes no SVG. |
| frequency | number | Não | Frequência base; padrão 0.4. |
| octaves | number | Não | Número de oitavas; 6. |
| slope | number | Não | Inclinação linear por canal; 0.15. |
| noiseOpacity | number | Não | Opacidade do retângulo de ruído; 0.6. |
| atributos SVG | ComponentProps<"svg"> | Não | Props SVG padrão do React. |

## Referências
- Documentação oficial: https://magicui.design/docs/components/noise-texture
- Repositório original: https://github.com/magicuidesign/magicui
- Fonte do código: https://magicui.design/r/noise-texture.json

O `noiseOpacity` atua no retângulo, enquanto o SVG mantém classes padrão de opacidade `opacity-50` e `dark:opacity-[0.75]`.
