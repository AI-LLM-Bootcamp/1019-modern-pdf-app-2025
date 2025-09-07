# Modern PDF CRUD App - Frontend (2025)

A modern Next.js frontend application for PDF CRUD operations with React 19.

## Technology Stack (2025)

- **Next.js**: 15.1.3
- **React**: 19
- **React DOM**: 19
- **Lodash**: 4.17.21 (for utility functions)
- **CSS Modules**: For styling (same approach as original)

## Setup Instructions

### Prerequisites
- Node.js 18+ (recommended: Node.js 20+)
- npm (comes with Node.js)

### Installation

1. Install dependencies:
```bash
npm install
```

2. Set up environment variables:
Create a `.env.local` file in the root directory:
```bash
NEXT_PUBLIC_API_URL=http://localhost:8000
```

3. Start the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:3000`

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run lint` - Run ESLint

## Key Features

- Upload PDF files to AWS S3
- View list of uploaded PDFs
- Edit PDF names
- Filter PDFs (All, Selected, Not Selected)
- Delete PDFs
- Responsive design with CSS modules

## Key Differences from Original Version

- **Next.js 15.1.3**: Latest Next.js version with improved performance and features
- **React 19**: Latest React version with enhanced concurrent features
- **Same functionality**: All UI components and features remain identical
- **Same styling approach**: CSS modules preserved as in original
- **Same component structure**: All components maintain the same structure and patterns

## Project Structure

```
pdf-app/
├── components/
│   ├── layout.js          # Layout wrapper component
│   ├── pdf.js             # Individual PDF item component
│   └── pdf-list.js        # PDF list and upload component
├── pages/
│   ├── _app.js            # App wrapper
│   ├── _document.js       # HTML document structure
│   └── index.js           # Home page
├── styles/
│   ├── globals.css        # Global styles
│   ├── Home.module.css    # Home page styles
│   ├── layout.module.css  # Layout component styles
│   ├── pdf.module.css     # PDF component styles
│   └── pdf-list.module.css # PDF list component styles
├── public/
│   └── [static assets]    # Images, icons, etc.
└── package.json           # Dependencies and scripts
```

## Backend Integration

This frontend connects to a FastAPI backend. Make sure the backend is running on `http://localhost:8000` or update the `NEXT_PUBLIC_API_URL` environment variable accordingly.