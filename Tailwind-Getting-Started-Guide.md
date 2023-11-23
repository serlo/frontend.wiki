## Official Docs
- [Cheatsheet](https://tailwindcomponents.com/cheatsheet/)
- [Docs](https://tailwindcss.com/docs)

## Working with tailwind in the frontend

### Setup
First make sure [to setup VSCode correctly](https://github.com/serlo/frontend/wiki/VS-Code). 

For the best tailwind experience you should have at least `Prettier` and `Tailwind CSS IntelliSense` installed and add this setting to your config:
```
"tailwindCSS.experimental.classRegex": ["cn\\(([^)]*)\\)"]
```

### Getting started

Usually just using a string is enough.

```tsx
<div className="bg-brand-100 p-3">
  👋
</div>
```

For everything more complex we have the `cn` helper. It's basically a wrapper around [clsx](https://github.com/lukeed/clsx).

You can use it for conditional classes and multiple lines to make complex styles more readable.

**Example with a lot of classNames**
```tsx
<button
  className={cn(
    `mt-10 block inline-block w-full border border-transparent px-[22px] py-2 py-2
    text-lg font-bold shadow-menu transition-all hover:border-black focus-visible:border-black`
  )}
>
  👍 
</button>
```
The indentation has to be done manually unfortunately, but Prettier sorts the classNames automatically even across the lines.

**Example with conditionals**
```tsx
<div
  className={cn(
    'text-base italic',
    inlineFeedback ? 'ml-3 inline-block' : 'mt-5'
  )}
>
  👋 
</div>
```
Like in `clsx` you can pass multiple arguments to `cn`. Even different types are supported so you can mix and match template strings, strings and conditionals.


## Move from `styled` or styled components to tailwind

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