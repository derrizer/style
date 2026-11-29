# Style

## Colors
| Name | HEX |
|---|---|
| `background` | `#fff7df` |
| `text-primary` | `#000000` |
| `accent` | `#343474` |
| `danger` | `#a63a3a` |

## Typography
Serif Font (Main) - `Noto Serif`

## Components

### Button
Background color: accent (`#343474`)  
Text color: `#ffffff`  
Corner radius: 3px  
Font size: 25px  
Padding: Vertical - 16px; Horizontal - 32px

#### Button: hover
Background color: `#2f2f5b`

#### CSS
```
button { 
  background-color: #343474;
  font-family: 'Noto Serif', serif;
  color: #ffffff;
  font-size: 25px;
  padding: 16px 32px;
  border: none;
  border-radius: 3px;
  cursor: pointer;
  transition: background-color 0.2s ease;
  }

button:hover {
  background-color: #2f2f5b;
}
```
