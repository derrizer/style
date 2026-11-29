# Style

## Colors
Background: `#fff7df`  
Text (primary): `#000000`  
Accent: `#343474`  
Danger: `#a63a3a`  

## Typography

### Fonts
Serif Font (Main): `Noto Serif`

## Components

### Button
Background color: Accent (`#343474`)  
Text color: `#ffffff`  
Corner radius: 3px  
Font size: 25px  
Padding: Vertical - 16px; Horizontal - 32px

#### Button: hover
Background color: `#2f2f5b`

#### Danger button
Background color: Danger (`#a63a3a`)

#### Danger button: hover
Background color: `#8f2f2f`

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

button.danger {
  background-color: #a63a3a;
}

button.danger:hover {
  background-color: #8f2f2f;
}
```
