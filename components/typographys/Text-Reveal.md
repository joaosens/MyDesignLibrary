# Text Reveal — Magic UI

## O que é / Quando usar
Revela palavras progressivamente conforme a rolagem. A seção ocupa `200vh` e mantém o texto fixo durante parte da rolagem; adequado para frases de destaque e storytelling. `children` precisa ser uma string.

## Dependências necessárias
Instalação oficial: `pnpm dlx shadcn@latest add @magicui/text-reveal` (alternativa npm: `npx shadcn@latest add @magicui/text-reveal`). Requer React, Tailwind CSS, pacote `motion` (`motion/react`) e helper `cn` em `@/lib/utils` (convenção shadcn com `clsx` e `tailwind-merge`).

## Código do Componente
Caminho recomendado: `components/ui/text-reveal.tsx`

```tsx
"use client"
import { useRef, type ComponentPropsWithoutRef, type FC, type ReactNode } from "react"
import { motion, MotionValue, useScroll, useTransform } from "motion/react"
import { cn } from "@/lib/utils"

export interface TextRevealProps extends ComponentPropsWithoutRef<"div"> { children: string }
export const TextReveal: FC<TextRevealProps> = ({ children, className }) => {
  const sectionRef = useRef<HTMLDivElement | null>(null)
  const { scrollYProgress } = useScroll({ target: sectionRef })
  if (typeof children !== "string") throw new Error("TextReveal: children must be a string")
  const words = children.split(" ")
  return <div ref={sectionRef} className={cn("relative z-0 h-[200vh]", className)}>
    <div className="sticky top-0 mx-auto flex h-[50%] max-w-4xl items-center bg-transparent px-4 py-20">
      <span className="flex flex-wrap p-5 text-2xl font-bold text-black/20 md:p-8 md:text-3xl lg:p-10 lg:text-4xl xl:text-5xl dark:text-white/20">
        {words.map((word, i) => {
          const start = i / words.length, end = start + 1 / words.length
          return <Word key={i} progress={scrollYProgress} range={[start, end]}>{word}</Word>
        })}
      </span>
    </div>
  </div>
}
interface WordProps { children: ReactNode; progress: MotionValue<number>; range: [number, number] }
const Word: FC<WordProps> = ({ children, progress, range }) => {
  const opacity = useTransform(progress, range, [0, 1])
  return <span className="xl:lg-3 relative mx-1 lg:mx-1.5"><span className="absolute opacity-30">{children}</span><motion.span style={{ opacity }} className="text-black dark:text-white">{children}</motion.span></span>
}
```

## Exemplo de Uso
```tsx
import { TextReveal } from "@/components/ui/text-reveal"
export function Intro() { return <TextReveal>Magic UI will change the way you design.</TextReveal> }
```

## Props e Configurações
| Prop | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| children | string | Sim | Texto a revelar; código rejeita valor que não seja string. |
| className | string | Não | Classes aplicadas à seção. |
| demais atributos de div | React `ComponentPropsWithoutRef<"div">` | Não | Tipo herdado; implementação só desestrutura `children` e `className`. |

## Referências
- Documentação oficial: https://magicui.design/docs/components/text-reveal
- Repositório original: https://github.com/magicuidesign/magicui
- Fonte do código: https://magicui.design/r/text-reveal.json
