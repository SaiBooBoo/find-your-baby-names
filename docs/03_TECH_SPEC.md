# Technical Specification

## Frontend

### Pages

/
Homepage

/boy-names
Boy names listing

/girl-names
Girl names listing

/name/[slug]
Name details

/search
Search results

## State Management

Use:
- React Server Components
- URL Search Params

Avoid:
- Redux
- Global state unless necessary

## Styling

- TailwindCSS
- shadcn/ui

## SEO

Generate:
- Metadata
- Open Graph
- Structured Data

## Performance

Target:
- Lighthouse > 90
- CLS < 0.1
- LCP < 2.5s