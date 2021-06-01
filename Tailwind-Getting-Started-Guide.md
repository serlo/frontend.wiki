### Official Docs
- [Cheatsheet](https://tailwindcomponents.com/cheatsheet/)
- [Docs](https://tailwindcss.com/docs)

### Basic

before:

```jsx
<StyledDiv></StyledDiv>

const StyledDiv = styled.div`
  display: flex;
`
```

after:

```jsx
<div className="flex"></div>
```

### Spacing

```jsx
styled.div`
  margin: 24px 12px 6px;
`
```

=> `mx-3 mt-6 mb-1.5`

### Colors

```jsx
styled.div`
  color: ${(props) => props.theme.colors.brand};
`
```

=> `text-brand`

### Responsive

```jsx
styled.div`
  @media (min-width: ${(props) => props.theme.breakpoints.sm}) {
    margin-bottom: 20px;
  }
`
```

=> `sm:mb-5`

### Hover

```jsx
styled.div`
  &:hover {
    text-decoration: underline;
  }
`
```

=> `hover:underline`

### Many classes

before:

```jsx
<div className="mx-2 mt-4 mb-0.5 text-lg text-brand bg-white hover:bg-brand"></div>
```

after:

```jsx
<div
  className={clsx(
    'mx-2 mt-4 mb-0.5 text-lg text-brand',
    'bg-white hover:bg-brand'
  )}
></div>
```

(not more than 5 classes per line)

### Helper

`makeMargin` => `mx-side`

`makePrimaryButton` => `serlo-button serlo-make-interactive-primary`

### Props

before:

```jsx
<LinkSection full={isFull}/>

const LinkSection = styled.div<{ full?: boolean }>`
  margin-bottom: ${(props) => props.full && '1.5rem'};
  margin-top: ${(props) => (!props.full ? '20px' : '8px')};
`
```

after:

```jsx
<LinkSection className={clsx(isFull ? 'mb-6 mt-2' : 'mt-5')}
```