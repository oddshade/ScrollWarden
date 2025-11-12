# Scroll Warden

A single-page web application that allows users to upload multiple PDF documents, view them within the application, and ask AI-powered questions about their content. The AI provides intelligent answers with clickable citations that navigate directly to the specific pages in the PDFs.

## ✨ Features

- **📚 Multiple PDF Support**: Upload and manage multiple PDF documents simultaneously
- **🔍 AI-Powered Search**: Ask natural language questions about your PDF content
- **📍 Precise Citations**: Get clickable citations that take you directly to the relevant page
- **👁️ High-Performance PDF Viewer**: Custom-built viewer with lazy loading and zoom controls
- **💬 Interactive Chat**: Intuitive chat interface with message history
- **🎨 Modern UI**: Beautiful, responsive design with TailwindCSS
- **⚡ Browser-Based**: No installation required - runs entirely in your browser

<img width="640" height="338" alt="{9603510D-8469-4FCE-884F-4E5F197DCB9B}" src="https://github.com/user-attachments/assets/73169da0-2816-4901-a92f-f6f12c465c77" />
<img width="640" height="338" alt="{360859D9-6977-4626-97B1-BDF39B0BD8E8}" src="https://github.com/user-attachments/assets/338c694c-da7f-4452-a5fe-f31aaf8bfb44" />

## 🚀 Quick Start

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd scroll-warden
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables (optional)**

   Copy the example environment file and add your API keys:
   ```bash
   cp .env.example .env
   ```

   Edit `.env` and add your API keys:
   - **OpenAI**: Get from https://platform.openai.com/account/api-keys
   - **Gemini**: Get from https://makersuite.google.com/app/apikey

   The app works in demo mode without API keys for testing.

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Open in browser**

   Navigate to `http://localhost:5173` (or the port shown in your terminal)

### Production Build

To create a production build:
```bash
npm run build
npm run preview
```

## 🏗️ Architecture

This application is built with:

- **React 18** - UI framework
- **TypeScript** - Type safety and enhanced developer experience
- **Vite** - Fast build tool and development server
- **TailwindCSS** - Utility-first CSS styling
- **PDF.js** - PDF rendering and text extraction
- **ES Modules** - Modern JavaScript module system

### Project Structure

```
scroll-warden/
├── index.html                      # Main HTML entry point
├── package.json                    # Project dependencies and scripts
├── vite.config.ts                  # Vite configuration
├── tsconfig.json                   # TypeScript configuration
├── .env.example                    # Example environment variables
├── src/
│   ├── main.tsx                    # Application entry point
│   ├── App.tsx                     # Main application component
│   ├── types/
│   │   └── index.ts                # TypeScript type definitions
│   ├── components/
│   │   ├── PDFManagerSidebar.tsx   # Sidebar with PDF list and upload
│   │   ├── PDFViewer.tsx           # High-performance PDF viewer
│   │   ├── ChatPanel.tsx           # Chat interface
│   │   ├── WelcomeScreen.tsx       # Initial upload screen
│   │   ├── AIProviderSelector.tsx  # AI provider selection dropdown
│   │   └── MarkdownRenderer.tsx    # Markdown formatting for AI responses
│   └── services/
│       ├── aiService.ts            # AI integration and response parsing
│       ├── pdfProcessor.ts         # PDF text extraction
│       └── providers/
│           ├── index.ts            # Provider registry and exports
│           ├── openaiProvider.ts   # OpenAI GPT integration
│           ├── geminiProvider.ts   # Google Gemini integration
│           └── promptUtils.ts      # Prompt construction utilities
└── README.md
```

## 🔧 Configuration

### AI Service Setup

The application supports multiple AI providers with easy switching between them:

#### Supported AI Providers

- **OpenAI GPT** - GPT-4o Mini model (gpt-4o-mini-2024-07-18)
- **Google Gemini** - Gemini 2.5 Flash model

To use real AI services instead of demo mode, add your API keys to the `.env` file (see Quick Start section above). You can switch between providers in real-time using the provider selector in the chat panel header.

#### Provider Features

- **Real-time switching**: Change providers without restarting the application
- **Status indicators**: Visual feedback showing connection status for each provider
- **Fallback to demo**: If no valid API key is found, the app uses mock responses
- **Individual configuration**: Each provider has optimized settings (temperature, token limits, etc.)
- **Markdown rendering**: AI responses are rendered with rich formatting (headers, lists, bold, italic, code blocks)

## 💡 Usage

1. **Upload PDFs**: Drag and drop or click to upload one or more PDF files
2. **Wait for Processing**: The app will extract text from each PDF with page markers
3. **Ask Questions**: Type questions about your PDF content in the chat panel
4. **Get Answers**: Receive AI responses with clickable source citations
5. **Navigate**: Click citations to jump directly to the referenced page in the PDF viewer

## 🎯 Key Features in Detail

### PDF Viewer
- **Lazy Loading**: Pages render only when visible for optimal performance
- **Zoom Controls**: Zoom in/out with percentage display
- **Page Navigation**: Precise programmatic scrolling to specific pages
- **Canvas Rendering**: High-quality PDF rendering using HTML5 Canvas

### Chat Interface
- **Message History**: Persistent conversation with timestamps
- **Citation Buttons**: Clickable citations that navigate to PDF pages
- **Auto-resize Input**: Text area expands as you type
- **Thinking Animation**: Visual feedback during AI processing
- **Rich Text Rendering**: AI responses support markdown formatting (headers, lists, **bold**, *italic*, `code`)

### Sidebar Management
- **Collapsible**: Hide/show sidebar with smooth animations
- **Resizable**: Drag to adjust sidebar width
- **File Status**: Visual indicators for processing and error states
- **Drag & Drop**: Upload files by dragging anywhere in the sidebar

## 🔧 Development

### Adding New Features

The modular architecture makes it easy to extend:

1. **New Components**: Add React components in `src/components/`
2. **New Services**: Add service modules in `src/services/`
3. **Type Definitions**: Update types in `src/types/index.ts`
4. **Styling**: Use TailwindCSS classes throughout

### Performance Considerations

- **Lazy Loading**: PDF pages only render when visible
- **Aggressive Pre-loading**: Pages near viewport are pre-rendered
- **Canvas Optimization**: Efficient canvas management for memory usage
- **Text Extraction**: Processes PDFs incrementally with progress feedback

### Browser Compatibility

- **Modern Browsers**: Chrome, Firefox, Safari, Edge (latest versions)
- **ES Modules**: Requires browsers with ES2020 support
- **PDF.js**: Uses WebAssembly for optimal PDF processing
- **File API**: Requires modern File and ArrayBuffer support

## 🐛 Troubleshooting

### Common Issues

1. **PDFs Not Loading**
   - Ensure PDFs are not password-protected
   - Check browser console for specific error messages
   - Try with a different PDF file

2. **Text Extraction Issues**
   - Some PDFs (especially scanned images) may have limited text
   - The app will show warnings for image-based PDFs
   - Consider using OCR-enabled PDFs

3. **AI Responses Not Working**
   - Check which provider you've selected in the chat header
   - Verify the correct API key is set in your `.env` file:
     - OpenAI: `VITE_OPENAI_API_KEY=sk-...`
     - Gemini: `VITE_GEMINI_API_KEY=...`
   - Check browser console for specific error messages
   - Mock responses work without any configuration

4. **Provider Selection Issues**
   - If the provider dropdown shows "Demo Mode", check your API key format
   - OpenAI keys should start with `sk-`
   - Gemini keys are typically 39+ characters long
   - Restart your development server after changing `.env` files
   - Use browser dev tools to check if environment variables are loaded

5. **Performance Issues**
   - Try with smaller PDF files first
   - Close other browser tabs to free memory
   - Check if lazy loading is working correctly

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues, feature requests, or pull requests.

## 🙏 Acknowledgments

- **PDF.js** - Mozilla's excellent PDF rendering library
- **React** - The foundation of our UI
- **TailwindCSS** - For beautiful, responsive styling
- **TypeScript** - For robust type safety
