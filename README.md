# Calculadora de Propinas

[![Netlify Status](https://api.netlify.com/api/v1/badges/fe3186/deploy-status)](https://calculadora-propinas-fe3186.netlify.app/)

Aplicación web para calcular propinas en restaurantes. Permite seleccionar ítems del menú, gestionar una orden y calcular automáticamente el subtotal, propina y total a pagar.

## Demo

[https://calculadora-propinas-fe3186.netlify.app/](https://calculadora-propinas-fe3186.netlify.app/)

## Tecnologías

- **React 19** — UI declarativa con componentes funcionales
- **TypeScript 6** — Tipado estático estricto en toda la aplicación
- **Vite 8** — Bundler y servidor de desarrollo ultrarrápido
- **Tailwind CSS 4** — Estilos utilitarios responsivos

## Características técnicas destacadas

### Custom Hook — `useOrder`

Toda la lógica de negocio de la orden está encapsulada en el hook `useOrder`, manteniendo los componentes limpios y enfocados en la presentación.

```ts
// src/hooks/useOrder.ts
export default function useOrder() {
  const [order, setOrder] = useState<OrderItem[]>([]);
  const [tip, setTip] = useState(0);

  const addItem = (item: MenuItem) => { /* lógica de agregar/incrementar */ };
  const removeItem = (id: MenuItem["id"]) => { /* filtrado inmutable */ };
  const placeOrder = () => { /* reset de estado */ };

  return { order, tip, setTip, addItem, removeItem, placeOrder };
}
```

### Tipado con TypeScript

Tipos definidos con composición (`&`) para reutilización y consistencia:

```ts
// src/types/index.ts
export type MenuItem = {
  id: number;
  name: string;
  price: number;
};

export type OrderItem = MenuItem & {
  quantity: number;
};
```

Los props de cada componente están tipados con tipos locales:

```ts
type OrderContentsProps = {
  order: OrderItem[];
  removeItem: (id: MenuItem["id"]) => void;
};
```

### `useMemo` para cálculos derivados

Los totales se calculan con `useMemo` para evitar recálculos innecesarios en cada render:

```ts
// src/components/OrderTotals.tsx
const subtotalAmount = useMemo(
  () => order.reduce((total, item) => total + item.quantity * item.price, 0),
  [order]
);
const tipAmount  = useMemo(() => subtotalAmount * tip, [subtotalAmount, tip]);
const totalAmount = useMemo(() => subtotalAmount + tipAmount, [subtotalAmount, tipAmount]);
```

### Helper de formato de moneda

Función utilitaria que usa la API nativa `Intl.NumberFormat` para formatear valores monetarios:

```ts
// src/helpers/index.ts
export function formatCurrency(quantity: number) {
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: "USD",
  }).format(quantity);
}
```

### Arquitectura de componentes

```
App
├── MenuItem          — Ítem del menú, dispara addItem al hacer clic
├── OrderContents     — Lista de la orden con opción de eliminar ítems
├── TipPercentageForm — Selección de porcentaje de propina (10%, 20%, 50%)
└── OrderTotals       — Subtotal, propina y total con botón de confirmar
```

La renderización condicional de la sección de orden evita mostrar componentes vacíos:

```tsx
{order.length ? (
  <>
    <OrderContents order={order} removeItem={removeItem} />
    <TipPercentageForm setTip={setTip} tip={tip} />
    <OrderTotals order={order} tip={tip} placeOrder={placeOrder} />
  </>
) : (
  <p className="text-center">La orden está vacía</p>
)}
```

## Estructura del proyecto

```
src/
├── components/
│   ├── MenuItem.tsx
│   ├── OrderContents.tsx
│   ├── OrderTotals.tsx
│   └── TipPercentageForm.tsx
├── data/
│   └── db.ts          # Datos del menú tipados
├── helpers/
│   └── index.ts       # formatCurrency
├── hooks/
│   └── useOrder.ts    # Custom hook principal
├── types/
│   └── index.ts       # MenuItem, OrderItem
├── App.tsx
└── main.tsx
```

## Instalación y uso

```bash
# Instalar dependencias
npm install

# Servidor de desarrollo
npm run dev

# Build de producción
npm run build
```

## Conceptos aplicados

| Concepto | Uso en el proyecto |
|---|---|
| Custom Hook | `useOrder` centraliza el estado y lógica de la orden |
| TypeScript | Tipos propios, props tipados, `Dispatch<SetStateAction<T>>` |
| `useMemo` | Cálculo de subtotal, propina y total |
| Inmutabilidad | `map`, `filter` y spread para actualizar arrays de estado |
| Helper functions | `formatCurrency` con `Intl.NumberFormat` |
| Renderizado condicional | Panel de orden visible solo cuando hay ítems |
| Composición de tipos | `OrderItem = MenuItem & { quantity: number }` |
| Datos tipados | `menuItems: MenuItem[]` en capa de datos separada |
