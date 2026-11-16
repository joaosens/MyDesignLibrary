# Spotlight — Aceternity UI

## O que é / Quando usar
SVG decorativo com feixe de luz amplo e desfocado. É absoluto e usa animação CSS de entrada; posicione em um pai `relative` com dimensões adequadas, como uma hero. Não rastreia ponteiro.

## Dependências necessárias
Instalação: `npx shadcn@latest add @aceternity/spotlight` (requer registry `@aceternity` configurado conforme a documentação CLI). Requer React, Tailwind CSS e helper `cn` em `@/lib/utils`. Acrescente a animação publicada:
```css
@import "tailwindcss";
@theme inline { --animate-spotlight: spotlight 2s ease 0.75s 1 forwards; }
@keyframes spotlight {
  0% { opacity: 0; transform: translate(-72%, -62%) scale(0.5); }
  100% { opacity: 1; transform: translate(-50%, -40%) scale(1); }
}
```

## Código do Componente
Caminho recomendado: `components/ui/spotlight.tsx`

```tsx
import React from "react"
import { cn } from "@/lib/utils"
type SpotlightProps = { className?: string; fill?: string }
export const Spotlight = ({className,fill}:SpotlightProps) => <svg className={cn("animate-spotlight pointer-events-none absolute z-[1] h-[169%] w-[138%] lg:w-[84%] opacity-0",className)} xmlns="http://www.w3.org/2000/svg" viewBox="0 0 3787 2842" fill="none">
 <g filter="url(#filter)"><ellipse cx="1924.71" cy="273.501" rx="1924.71" ry="273.501" transform="matrix(-0.822377 -0.568943 -0.568943 0.822377 3631.88 2291.09)" fill={fill||"white"} fillOpacity="0.21"/></g>
 <defs><filter id="filter" x="0.860352" y="0.838989" width="3785.16" height="2840.26" filterUnits="userSpaceOnUse" colorInterpolationFilters="sRGB"><feFlood floodOpacity="0" result="BackgroundImageFix"/><feBlend mode="normal" in="SourceGraphic" in2="BackgroundImageFix" result="shape"/><feGaussianBlur stdDeviation="151" result="effect1_foregroundBlur_1065_8"/></filter></defs>
</svg>
```

## Exemplo de Uso
```tsx
import { Spotlight } from "@/components/ui/spotlight"
export function Hero(){return <section className="relative isolate min-h-96 overflow-hidden bg-black"><Spotlight className="-top-40 left-0 md:left-60" fill="white"/><div className="relative z-10 p-16 text-white">Destaque</div></section>}
```

## Props e Configurações
| Prop | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| className | string | Não | Classes adicionais no SVG. |
| fill | string | Não | Cor de preenchimento; padrão efetivo `white`. |

## Referências
- Documentação oficial: https://ui.aceternity.com/components/spotlight
- Repositório original: https://github.com/aceternity/aceternity-ui
- Fonte do código: https://ui.aceternity.com/registry/spotlight.json
- CLI oficial: https://ui.aceternity.com/docs/cli

O arquivo fornecido importava `../ui/spotlight`; a localização acima segue o destino padrão da CLI. CSS reproduz configuração Tailwind v4 da documentação.
