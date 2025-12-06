# Global Numeral Systems Explorer

An interactive learning application that explores how different cultures represent, express, and conceptualize numbers. The app bridges mathematics and linguistics by teaching numeral systems through pattern recognition, cultural context, and hands-on problem-solving.

## Features

### 🗂️ Numeral System Library
A browsable catalog of numeral systems including:
- **Roman Numerals** - Classical European system
- **Mayan Numerals** - Vigesimal (base-20) system with zero
- **Chinese Numerals** - Traditional and modern Chinese number systems
- **Babylonian Numerals** - Sexagesimal (base-60) cuneiform system
- **Yoruba Numerals** - Vigesimal system with unique subtraction patterns
- **Inuktitut Numerals** - Base-20 system from Inuit culture

Each entry includes:
- Base structure and mathematical foundation
- Morphology and construction rules
- Recursive or hierarchical logic
- Cultural and historical context
- Interactive examples

### 🔄 Converter Engine
- Convert any Arabic numeral into selected cultural numeral systems
- Reverse-convert from cultural systems back to Arabic numerals
- Step-by-step explanations revealing transformation logic

### 🧩 Practice Zone
Linguistics Olympiad-style puzzles featuring:
- Pattern identification tasks
- Number construction challenges
- Full problem-solving exercises
- Ideal for students preparing for linguistics or mathematics competitions

## Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd assignment12
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

### Building for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## Project Structure

```
assignment12/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── Library/
│   │   ├── Converter/
│   │   ├── Practice/
│   │   └── common/
│   ├── utils/
│   │   └── numeralSystems.js
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── package.json
├── vite.config.js
└── README.md
```

## Technologies Used

- **React** - UI library
- **React Router** - Navigation
- **Vite** - Build tool and dev server
- **Vanilla CSS** - Styling

## Contributing

This is an educational project. Feel free to:
- Add more numeral systems
- Improve the converter algorithms
- Create new puzzle types
- Enhance the UI/UX

## License

MIT License

## Acknowledgments

Inspired by Linguistics Olympiad problem design and cross-cultural numeral system research.

