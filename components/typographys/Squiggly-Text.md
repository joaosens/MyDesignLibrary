# Squiggly Text — Aceternity UI

## O que é / Quando usar
Envolve conteúdo com distorção ondulada feita por filtros SVG de turbulência/deslocamento, alternados continuamente com Motion. Bom para rótulos ou trechos curtos que pedem ênfase visual.

## Dependências necessárias
Instalação: `npx shadcn@latest add @aceternity/squiggly-text` (registry `@aceternity` conforme CLI). Requer React, Tailwind CSS, pacote `motion` importado como `motion/react` e helper `cn` em `@/lib/utils`.

## Código do Componente
Caminho recomendado: `components/ui/squiggly-text.tsx`

```tsx
"use client"
import React, {useId} from "react"
import {motion,useTime,useTransform} from "motion/react"
import {cn} from "@/lib/utils"
export interface SquigglyTextProps { children: React.ReactNode; className?: string; style?: React.CSSProperties; steps?: number; stepDuration?: number; scale?: number | [number,number]; baseFrequency?: number; numOctaves?: number; as?: "span" | "div" }
export function SquigglyText({children,steps=5,stepDuration=80,scale=[6,8],baseFrequency=0.02,numOctaves=3,as="span",className,style}:SquigglyTextProps){
 const reactId=useId(), safeId=reactId.replace(/[:_]/g,""), filterId=(i:number)=>`squiggly-${safeId}-${i}`
 const filters=React.useMemo(()=>Array.from({length:steps},(_,i)=>`url(#${filterId(i)})`),[steps,safeId])
 const time=useTime(), filter=useTransform(time,t=>filters[Math.floor(t/stepDuration)%filters.length])
 const scaleAt=(i:number)=>Array.isArray(scale)?scale[i%scale.length]:scale
 const Wrapper=as==="div"?motion.div:motion.span
 return <Wrapper style={{filter,...style}} className={cn("inline-block",className)}><svg aria-hidden className="pointer-events-none absolute h-0 w-0 overflow-hidden" xmlns="http://www.w3.org/2000/svg"><defs>{Array.from({length:steps}).map((_,i)=><filter id={filterId(i)} key={i}><feTurbulence baseFrequency={baseFrequency} numOctaves={numOctaves} result="noise" seed={i}/><feDisplacementMap in="SourceGraphic" in2="noise" scale={scaleAt(i)}/></filter>)}</defs></svg>{children}</Wrapper>
}
```

## Exemplo de Uso
```tsx
import { SquigglyText } from "@/components/ui/squiggly-text"
export function Label(){return <h2 className="text-4xl font-bold"><SquigglyText className="text-primary">Texto ondulado</SquigglyText></h2>}
```

## Props e Configurações
| Prop | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| children | ReactNode | Sim | Nós/texto envolvido pelo efeito. |
| className | string | Não | Classes do wrapper. |
| style | CSSProperties | Não | Estilos inline; espalhado após o filtro animado e pode sobrescrever `filter`. |
| steps | number | Não | Quadros de filtro; padrão 5. |
| stepDuration | number | Não | Intervalo em ms; 80. |
| scale | number \| [number, number] | Não | Deslocamento; [6, 8]. |
| baseFrequency | number | Não | Frequência da turbulência; 0.02. |
| numOctaves | number | Não | Oitavas; 3. |
| as | "span" \| "div" | Não | Wrapper; `span`. |

## Referências
- Documentação oficial: https://ui.aceternity.com/components/squiggly-text
- Repositório original: https://github.com/aceternity/aceternity-ui
- Fonte do código: https://ui.aceternity.com/registry/squiggly-text.json
- CLI oficial: https://ui.aceternity.com/docs/cli

O arquivo anexado continha somente o import; fonte completa foi consultada no registro oficial.
