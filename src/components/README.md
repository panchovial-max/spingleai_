# Components

This directory contains reusable React components for the SpingleAI application.

## Structure

- `common/` - Common UI components (Button, Input, Modal, etc.)
- `layout/` - Layout components (Header, Footer, Sidebar, etc.)
- `features/` - Feature-specific components
- `forms/` - Form components and validation

## Guidelines

1. Each component should be in its own directory
2. Include a `README.md` for complex components
3. Use TypeScript for type safety
4. Follow the naming convention: PascalCase
5. Export components as default exports

## Example

```typescript
// Button/index.tsx
import React from 'react';

interface ButtonProps {
  children: React.ReactNode;
  onClick?: () => void;
  variant?: 'primary' | 'secondary';
}

const Button: React.FC<ButtonProps> = ({ children, onClick, variant = 'primary' }) => {
  return (
    <button 
      className={`btn btn-${variant}`}
      onClick={onClick}
    >
      {children}
    </button>
  );
};

export default Button;
```
