This document outlines the coding style guidelines for the AUCC project. Following these guidelines ensures consistency across the codebase and makes it easier for team members to collaborate.

## Project Structure

We follow the Next.js App Router structure with a clear separation of concerns:

```
src/
  app/
    (frontend)/           # Frontend routes and pages
      _components/        # Shared frontend components
      [route]/
        _components/      # Route-specific components
        page.tsx         # Page component
        layout.tsx       # Layout component
    (payload)/           # Payload CMS routes
  collections/          # Payload collections
  components/          # Global shared components
  queries/            # Data fetching functions
  lib/               # Shared utilities and configurations
```

### Component Organization

1. **Global Components**

   - Located in `src/components/`
   - Shared across multiple routes
   - Use barrel exports (index.ts) for these components

2. **Route Components**

   - Located in `src/app/(frontend)/[route]/_components/`
   - Specific to a single route
   - Do NOT use barrel exports for co-located components
   - Name files with PascalCase (e.g., `RiverCard.tsx`)

3. **Layout Components**
   - Located in `src/app/(frontend)/[route]/layout.tsx`
   - Define the layout for a route segment

## Component Patterns

### Function Components

- Use regular function declarations instead of arrow functions
- Name components using PascalCase
- Place hooks at the top of the component
- Group related state variables

```typescript
// Good
function RiverCard({ title, description }: RiverCardProps) {
  const [isExpanded, setIsExpanded] = useState(false)
  return (/* ... */)
}

// Bad
const RiverCard = ({ title, description }: RiverCardProps) => {
  const [isExpanded, setIsExpanded] = useState(false)
  return (/* ... */)
}
```

### Props and Types

- Use interface for props
- Prefix interface names with component name
- Make props optional when they have default values
- Place interfaces/types near the components that use them

```typescript
interface RiverCardProps {
  title: string
  description?: string
  onClick?: () => void
}

function RiverCard({
  title,
  description = '',
  onClick,
}: RiverCardProps) {
  return (/* ... */)
}
```

### Server vs Client Components

- Default to Server Components
- Use 'use client' directive only when needed
- Place 'use client' at the top of the file

```typescript
// Only add when component needs client-side features
'use client'

function InteractiveComponent() {
  // Client-side logic here
}
```

## CSS and Styling

We use Tailwind CSS with a few key principles:

- Use utility classes directly in JSX
- Extract common patterns into components
- Use the `cn()` utility for conditional classes
- Avoid CSS modules unless necessary

```typescript
function Button({ variant = 'primary', className, ...props }) {
  return (
    <button
      className={cn(
        'rounded px-4 py-2 font-medium',
        {
          'bg-blue-500 text-white': variant === 'primary',
          'bg-gray-200 text-gray-800': variant === 'secondary',
        },
        className
      )}
      {...props}
    />
  )
}
```

## Data Fetching

- Place query functions in `src/queries/`
- Use TypeScript for type safety
- Handle errors appropriately
- Implement proper caching strategies

```typescript
async function getRiverBySlug(slug: string): Promise<River | null> {
  try {
    const payload = await getPayloadClient()
    const { docs } = await payload.find({
      collection: 'rivers',
      where: { slug: { equals: slug } },
    })
    return docs[0] || null
  } catch (error) {
    console.error('Failed to fetch river:', error)
    return null
  }
}
```

## Error Handling

- Use try/catch blocks for error handling
- Create custom error types when needed
- Always type error objects

```typescript
// Good
try {
  await saveData()
} catch (error) {
  if (error instanceof ApiError) {
    handleApiError(error)
  } else {
    console.error('Unknown error:', error)
  }
}

// Bad
try {
  await saveData()
} catch (error) {
  console.error(error)
}
```

## Comments and Documentation

- Write self-documenting code when possible
- Use JSDoc for public APIs and complex functions
- Keep comments focused and up-to-date

```typescript
/**
 * Fetches user data from the API
 * @param id - The user's unique identifier
 * @returns The user object if found, null otherwise
 * @throws {ApiError} When the API request fails
 */
async function getUser(id: string): Promise<User | null> {
  // ...
}
```

## File Organization

- One component per file
- Use index files for barrel exports
- Group related components in directories
- Use consistent file naming

```
src/
  components/
    Button/
      Button.tsx
      Button.test.tsx
      index.ts
    Card/
      Card.tsx
      Card.test.tsx
      index.ts
  hooks/
    useAuth.ts
    useForm.ts
  utils/
    format.ts
    validation.ts
```

## Best Practices

1. **DRY (Don't Repeat Yourself)**

   - Extract reusable logic into hooks or utilities
   - Create shared components for common patterns

2. **SOLID Principles**

   - Single Responsibility: Each component/function should do one thing
   - Open/Closed: Open for extension, closed for modification
   - Interface Segregation: Keep interfaces focused and minimal
   - Dependency Inversion: Depend on abstractions, not implementations

3. **Performance**

   - Use React.memo for expensive components
   - Avoid unnecessary re-renders
   - Optimize images and assets
   - Use proper key props in lists

4. **Accessibility**
   - Use semantic HTML elements
   - Include ARIA attributes when needed
   - Ensure keyboard navigation works
   - Maintain proper color contrast

## Route Organization

- Use meaningful route segments
- Implement proper loading and error states
- Keep page components focused on layout and data fetching
- Extract complex UI logic into components

```typescript
// page.tsx
async function RiversPage() {
  const rivers = await getRivers()

  return (
    <Suspense fallback={<RiversGridFallback />}>
      <RiversGrid rivers={rivers} />
    </Suspense>
  )
}
```

## Performance Best Practices

1. **Server Components**

   - Use Server Components by default
   - Move client-side logic to leaf components
   - Implement proper component boundaries

2. **Data Fetching**

   - Use parallel data fetching when possible
   - Implement caching where appropriate
   - Handle loading and error states

3. **Images**

   - Use Next.js Image component
   - Specify proper sizes

## Tools

Our project uses several tools to maintain code quality:

- **Prettier**: Code formatting
- **ESLint**: Code linting
- **TypeScript**: Static type checking
- **Husky**: Git hooks
- **lint-staged**: Pre-commit checks

These tools run automatically but can also be run manually:

```bash
# Check types
pnpm tsc

# Lint code
pnpm lint

# Format code
pnpm format
```
