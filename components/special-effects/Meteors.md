# Meteors — Magic UI

## O que é / Quando usar
Efeito decorativo de chuva de meteoros com pequenos elementos posicionados absolutamente. Use dentro de contêiner `relative` com altura e `overflow-hidden`.

## Dependências necessárias
Instalação: `npx shadcn@latest add @magicui/meteors`. Requer React, Tailwind CSS, helper `cn` em `@/lib/utils` e configuração CSS `animate-meteor`/keyframe `meteor` do registro.

## Código do Componente
Caminho recomendado: `components/ui/meteors.tsx`

```tsx
"use client"
import React, { useEffect, useState } from "react"
import { cn } from "@/lib/utils"
interface MeteorsProps { number?: number; minDelay?: number; maxDelay?: number; minDuration?: number; maxDuration?: number; angle?: number; className?: string }
export const Meteors = ({ number=20, minDelay=0.2, maxDelay=1.2, minDuration=2, maxDuration=10, angle=215, className }: MeteorsProps) => {
 const [meteorStyles,setMeteorStyles]=useState<Array<React.CSSProperties>>([])
 useEffect(()=>{ const styles=[...new Array(number)].map(()=>({"--angle":-angle+"deg",top:"-5%",left:`calc(0% + ${Math.floor(Math.random()*window.innerWidth)}px)`,animationDelay:Math.random()*(maxDelay-minDelay)+minDelay+"s",animationDuration:Math.floor(Math.random()*(maxDuration-minDuration)+minDuration)+"s"})); setMeteorStyles(styles) },[number,minDelay,maxDelay,minDuration,maxDuration,angle])
 return <>{meteorStyles.map((style,idx)=><span key={idx} style={style} className={cn("animate-meteor pointer-events-none absolute size-0.5 rotate-(--angle) rounded-full bg-zinc-500 shadow-[0_0_0_1px_#ffffff10]",className)}><div className="pointer-events-none absolute top-1/2 -z-10 h-px w-12.5 -translate-y-1/2 bg-linear-to-r from-zinc-500 to-transparent" /></span>)}</>
}
```

Configuração CSS Tailwind v4 do registro:
```css
@theme {
  --animate-meteor: meteor 5s linear infinite;
  @keyframes meteor {
    0% { transform: rotate(var(--angle)) translateX(0); opacity: 1; }
    70% { opacity: 1; }
    100% { transform: rotate(var(--angle)) translateX(-500px); opacity: 0; }
  }
}
```

## Exemplo de Uso
```tsx
import { Meteors } from "@/components/ui/meteors"
export function MeteorPanel(){ return <div className="relative h-[500px] w-full overflow-hidden rounded-lg border"><Meteors number={30}/><span className="relative z-10">Meteors</span></div> }
```

## Props e Configurações
| Prop | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| number | number | Não | Quantidade; padrão 20. |
| minDelay | number | Não | Atraso mínimo em segundos; 0.2. |
| maxDelay | number | Não | Atraso máximo; 1.2. |
| minDuration | number | Não | Duração mínima em segundos; 2. |
| maxDuration | number | Não | Duração máxima; 10. |
| angle | number | Não | Ângulo em graus; 215. |
| className | string | Não | Classes adicionais nas trilhas. |

## Referências
- Documentação oficial: https://magicui.design/docs/components/meteors
- Repositório original: https://github.com/magicuidesign/magicui
- Fonte do código e CSS: https://magicui.design/r/meteors.json

O arquivo recebido contém apenas um import; o código acima foi obtido do registro oficial atual.
