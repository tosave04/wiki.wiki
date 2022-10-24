# TypeScript pour React

[Documentation](https://react-typescript-cheatsheet.netlify.app/docs/advanced/patterns_by_usecase/#wrappingmirroring)

## Les Props de composants

### Children
```jsx
children: React.ReactNode // Accepte tout ce que React peut rendre
childrenElement: JSX.Element // Un simple élément React
```

### props
```jsx
style: React.CSSProperties // Pour passer des styles aux props
onChange: React.FormEventHandler<HTMLInputElement>
props: React.ComponentPropsWithoutRef<"button"> // Pour transmettre les props d'un type d'élément (ex: button)
```