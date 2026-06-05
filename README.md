# Boas Práticas — React Rogan

Este documento define os padrões de desenvolvimento do projeto. Todo novo código deve seguir estas diretrizes.

---

## Stack Principal

| Tecnologia | Uso |
|---|---|
| **shadcn/ui** (Radix) | Componentes base em `src/components/ui/` |
| **Tailwind CSS v4** | Estilização utilitária |
| **Redux Toolkit** | Estado global (dialog, communicationBox, etc.) |
| **react-hook-form** | Formulários e validação |
| **@tanstack/react-table** | Tabelas (via `DataTable`) |
| **lucide-react** | Ícones |

---

## 1. Migração de MUI Material → shadcn/ui + Tailwind

> **Regra:** TODO componente novo DEVE usar shadcn/ui. Componentes antigos com `@mui/material` DEVEM ser migrados gradualmente.

### Tabela de Equivalências

| MUI | shadcn/ui + Tailwind |
|---|---|
| `<Box>` | `<div className="...">` |
| `<Stack>` | `<div className="flex flex-col gap-2">` |
| `<Typography variant="h6">` | `<h6 className="text-base font-semibold">` |
| `<Typography variant="body2">` | `<p className="text-sm text-muted-foreground">` |
| `<Button>` | `<Button>` de `@/components/ui/button` |
| `<TextField>` | `<Field>` + `<Input>` de `@/components/ui/field` |
| `<Select>` | `<Select>` de `@/components/ui/select` |
| `<Checkbox>` | `<Checkbox>` de `@/components/ui/checkbox` |
| `<RadioGroup>` | `<RadioGroup>` de `@/components/ui/radio-group` |
| `<Modal>` | `<Dialog>` de `@/components/ui/dialog` + `useDialogController` |
| `<CircularProgress>` | `<Spinner>` de `@/components/ui/spinner` ou `<Loader2 className="animate-spin" />` |
| `<Tooltip>` | `<Tooltip>` de `@/components/ui/tooltip` |
| `useTheme()` / `sx` | Classes Tailwind + `cn()` de `lib/utils` |
| `styled()` | Classes Tailwind + `cn()` + `cva()` se necessário |
| `@mui/icons-material` | `lucide-react` |

### Exemplo de Migração

**Antes (MUI):**
```tsx
import { Box, Typography, Button } from '@mui/material'

function Component() {
  return (
    <Box sx={{ display: 'flex', gap: 2, p: 2 }}>
      <Typography variant="body2">Texto</Typography>
      <Button variant="contained">Ação</Button>
    </Box>
  )
}
```

**Depois (shadcn/ui + Tailwind):**
```tsx
import { Button } from '@/components/ui/button'

function Component() {
  return (
    <div className="flex gap-2 p-2">
      <p className="text-sm text-muted-foreground">Texto</p>
      <Button>Ação</Button>
    </div>
  )
}
```

---

## 2. Componentes shadcn/ui

Todos os componentes base estão em `src/components/ui/`. Importe sempre pelo alias `@/components/ui/` ou `components/ui/`.

```tsx
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Dialog, DialogContent, DialogHeader, DialogTitle } from '@/components/ui/dialog'
```

### Componentes Disponíveis (31)

`accordion`, `alert`, `badge`, `breadcrumb`, `button`, `button-group`, `calendar`, `checkbox`, `combobox`, `command`, `dialog`, `dropdown-menu`, `empty`, `field`, `input`, `input-group`, `label`, `pagination`, `popover`, `progress`, `radio-group`, `select`, `separator`, `skeleton`, `spinner`, `switch`, `table`, `textarea`, `toggle`, `toggle-group`, `tooltip`

---

## 3. Botões — `<Button>`

Componente em `src/components/ui/button.tsx`.

### Variants

| Variant | Uso |
|---|---|
| `default` | **Ação principal** — fundo verde com borda (`bg-primary`) |
| `outline` | **Ação secundária** — fundo branco/cinza com borda (substituto do antigo `secondary` do MUI) |
| `destructive` | Ação destrutiva/exclusão — fundo vermelho |
| `secondary` | Fundo azul claro com gradiente |
| `ghost` | Sem fundo, apenas hover |
| `link` | Apenas texto sublinhado |

### Regra de uso

- **`default`** = ação primária (salvar, confirmar, avançar)
- **`outline`** = ação secundária (cancelar, limpar, voltar)
- Usar `isLoading` + `disabled` para estados de carregamento

### Exemplo

```tsx
import { Button } from '@/components/ui/button'

function Actions() {
  return (
    <div className="flex justify-end gap-2">
      <Button variant="outline" onClick={handleCancel}>
        Cancelar
      </Button>
      <Button onClick={handleSave} isLoading={isSaving}>
        Salvar
      </Button>
    </div>
  )
}
```

---

## 4. DataTable

Componente global em `src/components/DataTable.tsx`. Construído sobre `@tanstack/react-table`.

### Props principais

| Prop | Tipo | Descrição |
|---|---|---|
| `columns` | `ColumnDef<TData, TValue>[]` | Definição das colunas |
| `data` | `TData[]` | Dados da tabela |
| `isLoading` | `boolean` | Exibe skeleton loading |
| `enableRowSelection` | `boolean` | Habilita checkbox de seleção |
| `manualPagination` | `boolean` | Paginação controlada externamente |
| `manualSorting` | `boolean` | Sorting controlado externamente |
| `pagination` | `object` | `{ pageIndex, pageSize }` (manual) |
| `totalElements` | `number` | Total de itens (paginação manual) |
| `onPaginationChange` | `function` | Callback de mudança de página |
| `onSortingChange` | `function` | Callback de mudança de sorting |
| `onRowSelectionChange` | `function` | Callback com itens selecionados |
| `showPagination` | `boolean` | Exibir/ocultar paginação |
| `emptyState` | `ReactNode` | Conteúdo customizado para tabela vazia |

### Exemplo (`src/components/BackdropModal/modals/ModalEditPaymentCondition/Table.tsx`)

```tsx
import { useMemo } from 'react'
import { ColumnDef } from '@tanstack/react-table'
import { DataTable } from '@/components/DataTable'

interface DataTableRow {
  id: number
  filial: string
  condicao: string
  selecionado: string
}

const columns: ColumnDef<DataTableRow>[] = [
  { accessorKey: 'filial', header: 'Filial' },
  { accessorKey: 'condicao', header: 'Condição de Pagamento' },
  { accessorKey: 'selecionado', header: 'Selecionado' },
]

export function Table() {
  const data = useMemo(() => [
    { id: 1, filial: 'Matriz', condicao: 'À vista', selecionado: 'Sim' },
  ], [])

  return <DataTable data={data} columns={columns} />
}
```

### Exemplo com paginação manual e loading (`src/pages/Pedido/PedidoAutomatico/ProblemPackaging/TableProducts.tsx`)

```tsx
<DataTable
  columns={columns}
  data={data?.content ?? []}
  isLoading={isPenginDataTable || isLoading}
  manualPagination
  totalElements={data?.totalElements}
  pagination={{ pageIndex, pageSize }}
  onPaginationChange={setPagination}
/>
```

---

## 5. Modais com `useDialogController`

O controle de modais é feito via Redux. **NÃO use estado local (`useState`) para abrir/fechar modais.**

Hook em `src/store/features/dialog.ts`.

### API

```tsx
const { open, data, openDialog, closeDialog } = useDialogController<T>(id: string)
```

| Retorno | Tipo | Descrição |
|---|---|---|
| `open` | `boolean` | Estado atual do modal |
| `data` | `T \| undefined` | Dados tipados passados ao abrir |
| `openDialog(data?)` | `(data?: T) => void` | Abre o modal com dados opcionais |
| `closeDialog()` | `() => void` | Fecha o modal |

### Exemplo completo (`src/pages/Pedido/PedidoAutomatico/ProblemPackaging/index.tsx`)

```tsx
import { useDialogController } from '@/store/features/dialog'
import { Dialog, DialogContent, DialogHeader, DialogTitle } from '@/components/ui/dialog'
import { Button } from '@/components/ui/button'

function MyModal() {
  const { open, closeDialog, openDialog, data } = useDialogController<{ quantidade: number }>('myModal')

  return (
    <>
      <Button onClick={() => openDialog({ quantidade: 5 })}>Abrir Modal</Button>

      <Dialog open={open} onOpenChange={(open) => !open && closeDialog()}>
        <DialogContent>
          <DialogHeader>
            <DialogTitle>Meu Modal</DialogTitle>
          </DialogHeader>
          <p>Quantidade: {data?.quantidade}</p>
          <div className="flex justify-end gap-2">
            <Button variant="outline" onClick={closeDialog}>Cancelar</Button>
            <Button onClick={() => { /* ação */ }}>Confirmar</Button>
          </div>
        </DialogContent>
      </Dialog>
    </>
  )
}

### Exemplo com BackdropModal (legado)

O `BackdropModal` é o componente de modal construído sobre o Modal do MUI, ainda amplamente utilizado no projeto. Também usa o `useDialogController` para controle via Redux.

```tsx
import BackdropModal from '@/components/BackdropModal/index'
import { useDialogController } from '@/store/features/dialog'
import { Button } from '@/components/ui/button'

function MyModal() {
  const { open, closeDialog, openDialog, data } = useDialogController<{ id: number }>('myModal')

  return (
    <>
      <Button onClick={() => openDialog({ id: 1 })}>Abrir Modal</Button>

      <BackdropModal
        open={open}
        onClose={closeDialog}
        header="Título do Modal"
        width={600}
      >
        <div className="p-4 space-y-4">
          <p>Conteúdo do modal. ID: {data?.id}</p>
          <div className="flex justify-end gap-2">
            <Button variant="outline" onClick={closeDialog}>
              Cancelar
            </Button>
            <Button onClick={() => { /* ação */ }}>
              Confirmar
            </Button>
          </div>
        </div>
      </BackdropModal>
    </>
  )
}
```

---



## 6. Feedback com `communicationBox`

Para mensagens de feedback (success/error/warning), use o `communicationBox` do Redux.

Slice em `src/store/features/communicationBox.ts`.

### Uso

```tsx
import { useDispatch } from 'react-redux'
import { openCommunicationBox } from '@/store/features/communicationBox'

const dispatch = useDispatch()

dispatch(
  openCommunicationBox({
    severity: 'success', // 'success' | 'error' | 'warning'
    message: 'Operação realizada com sucesso.',
    description: 'Detalhes opcionais aqui.',
  })
)
```

### Exemplo real (`src/pages/Pedido/PedidoAutomatico/ProblemPackaging/index.tsx`)

```tsx
dispatch(
  openCommunicationBox({
    severity: 'warning',
    message: 'Não há produtos resolvidos com problemas de embalagem.',
    description: 'Verifique os filtros e tente novamente.',
  })
)
```

---

## 7. Formulários com `<Field>`

Para construção de formulários, SEMPRE use o componente `<Field>` de `src/components/ui/field.tsx` em conjunto com `react-hook-form`.

### Subcomponentes disponíveis

| Componente | Função |
|---|---|
| `<Field>` | Container do campo (suporta `orientation: vertical | horizontal | responsive`) |
| `<FieldLabel>` | Label do campo |
| `<FieldContent>` | Área de conteúdo (input, select, etc.) |
| `<FieldGroup>` | Agrupa múltiplos campos |
| `<FieldSet>` | Agrupa campos relacionados com legenda |
| `<FieldLegend>` | Legenda do FieldSet |
| `<FieldDescription>` | Texto de ajuda/descrição |
| `<FieldError>` | Exibição de erro |
| `<FieldTitle>` | Título dentro de um label de campo |
| `<FieldSeparator>` | Separador visual entre campos |

### Exemplo com `react-hook-form` + `Controller` (`src/pages/Quotes/NewQuote/steps/RegistrationQuote/DataQuote/index.tsx`)

```tsx
import { Controller, useFormContext } from 'react-hook-form'
import { Field, FieldGroup, FieldLabel } from '@/components/ui/field'
import { Input } from '@/components/ui/input'
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select'

function MyForm() {
  const { control } = useFormContext()

  return (
    <FieldGroup>
      <Controller
        name="title"
        control={control}
        render={({ field, fieldState }) => (
          <Field data-invalid={fieldState.invalid}>
            <FieldLabel className="font-bold">
              Título:<span className="text-red-500">*</span>
            </FieldLabel>
            <Input
              className="bg-input-soft"
              placeholder="Digite o título"
              aria-invalid={fieldState.invalid}
              {...field}
            />
            {fieldState.error && (
              <p className="text-destructive text-xs">{fieldState.error.message}</p>
            )}
          </Field>
        )}
      />

      <Controller
        name="status"
        control={control}
        render={({ field, fieldState }) => (
          <Field data-invalid={fieldState.invalid}>
            <FieldLabel>Status</FieldLabel>
            <Select value={field.value} onValueChange={field.onChange}>
              <SelectTrigger className="bg-input-soft" aria-invalid={fieldState.invalid}>
                <SelectValue placeholder="Selecione" />
              </SelectTrigger>
              <SelectContent>
                <SelectItem value="ativo">Ativo</SelectItem>
                <SelectItem value="inativo">Inativo</SelectItem>
              </SelectContent>
            </Select>
          </Field>
        )}
      />
    </FieldGroup>
  )
}
```

### Pattern de orientação horizontal

```tsx
<Field orientation="horizontal">
  <FieldLabel className="w-40">Label fixa à esquerda</FieldLabel>
  <FieldContent>
    <Input />
  </FieldContent>
</Field>
```

### Pattern de FieldSet com RadioGroup (`src/components/BackdropModal/modals/ModalEditPaymentCondition/index.tsx`)

```tsx
<FieldSet>
  <FieldLegend variant="label" className="text-xs!">
    Considerar promoções:
  </FieldLegend>
  <RadioGroup defaultValue="opcao1" className="flex">
    <FieldLabel htmlFor="opcao1">
      <Field orientation="horizontal" className="p-2!">
        <FieldContent>
          <FieldTitle className="text-xs">Opção 1</FieldTitle>
        </FieldContent>
        <RadioGroupItem value="opcao1" id="opcao1" className="w-fit!" />
      </Field>
    </FieldLabel>
  </RadioGroup>
</FieldSet>
```

---

## 8. Tailwind CSS

### Utilitário `cn()`

SEMPRE use o `cn()` de `lib/utils` para combinar classes condicionalmente:

```tsx
import { cn } from 'lib/utils'

<div className={cn('base-class', { 'active-class': isActive })} />
```

### Cores personalizadas do projeto

| Classe | Uso |
|---|---|
| `bg-input-soft` | Background de inputs |
| `bg-linear-to-b from-[#edffbd] to-[#d8ff6c]` | Gradient do header da DataTable |
| `text-secondary` | Cor secundária (texto) |
| `text-destructive` | Cor de erro/destrutivo |
| `text-muted-foreground` | Texto secundário/menos relevante |
| `border-primary` | Borda primária |
| `bg-primary` | Background primário |

### Patterns comuns

```tsx
/* Flex layout padrão */
<div className="flex items-center gap-2">

/* Grid responsivo */
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">

/* Card */
<div className="bg-white rounded-lg border p-4 shadow-xs">

/* Botão com ícone */
<Button>
  <Check className="size-4" />
  Confirmar
</Button>

/* Loading state */
<Button isLoading disabled>
  {isPending && <Loader2 className="animate-spin" />}
  Salvar
</Button>
```
