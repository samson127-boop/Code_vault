# Code Vault

> A modern code snippet management and sharing platform built with React and TypeScript, designed for developers to store, organize, search, and share code snippets efficiently across teams and projects.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![React](https://img.shields.io/badge/React-18.x-blue.svg)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.3-blue.svg)](https://www.typescriptlang.org/)

## 💎 About Code Vault

Code Vault is a comprehensive code snippet management platform that helps developers save time by organizing and sharing reusable code snippets. Whether you're a solo developer building a personal library or a team collaborating on shared code resources, Code Vault provides the tools you need to manage your code efficiently.

Built with modern web technologies, Code Vault offers syntax highlighting for 100+ languages, powerful search capabilities, version control for snippets, and seamless team collaboration features.

## 👥 Who Should Use Code Vault?

### Individual Developers
- Build personal code snippet library
- Organize snippets by language and tags
- Quick search and copy functionality
- Sync snippets across devices
- Export snippets for backup

### Development Teams
- Share code snippets across team
- Collaborate on snippet collections
- Review and approve snippets
- Maintain team coding standards
- Track snippet usage analytics

### Technical Writers
- Document code examples
- Create tutorial snippets
- Organize documentation code
- Share examples with readers
- Version control for examples

### Educators & Students
- Share coding examples
- Build learning resources
- Organize course materials
- Track student submissions
- Create coding challenges

### Open Source Maintainers
- Share common solutions
- Document API examples
- Provide integration snippets
- Build community resources
- Reduce duplicate questions

## ✨ Key Features

### Snippet Management
- **Create & Edit** - Rich code editor with syntax highlighting
- **Multi-Language Support** - 100+ programming languages
- **Version Control** - Track snippet changes over time
- **Tags & Categories** - Organize with flexible tagging
- **Favorites** - Quick access to frequently used snippets
- **Private & Public** - Control snippet visibility

### Code Editor
- **Syntax Highlighting** - Beautiful code formatting
- **Multiple Themes** - Light and dark editor themes
- **Line Numbers** - Easy code reference
- **Code Folding** - Collapse code sections
- **Auto-Indentation** - Smart code formatting
- **Multi-Tab Editing** - Work on multiple snippets

### Search & Discovery
- **Full-Text Search** - Search across all snippets
- **Filter by Language** - Find language-specific code
- **Tag-Based Search** - Search by tags and categories
- **Advanced Filters** - Date, author, popularity
- **Search History** - Quick access to recent searches
- **Trending Snippets** - Discover popular code

### Collaboration
- **Team Workspaces** - Shared snippet collections
- **Access Control** - Manage team permissions
- **Comments** - Discuss snippets with team
- **Code Review** - Review and approve snippets
- **Share Links** - Share snippets via URL
- **Embed Snippets** - Embed in documentation

### Organization
- **Collections** - Group related snippets
- **Folders** - Hierarchical organization
- **Smart Collections** - Auto-organize by criteria
- **Bulk Operations** - Manage multiple snippets
- **Import/Export** - Backup and migrate snippets
- **Archive** - Archive old snippets

### Integration
- **API Access** - RESTful API for integrations
- **CLI Tool** - Command-line snippet management
- **IDE Extensions** - VS Code, IntelliJ plugins
- **Browser Extension** - Save snippets from web
- **Webhooks** - Real-time notifications
- **GitHub Sync** - Sync with GitHub Gists

### Analytics
- **Usage Statistics** - Track snippet usage
- **Popular Snippets** - See most used code
- **Team Analytics** - Team usage insights
- **Search Analytics** - Popular search terms
- **Export Reports** - Download analytics data

## 🚀 Getting Started

### Prerequisites
- Node.js 18.x or higher
- npm or yarn package manager
- Modern web browser (Chrome, Firefox, Safari, Edge)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/samson127-boop/Code_vault.git
cd Code_vault
```

2. **Install dependencies**
```bash
npm install
# or
yarn install
```

3. **Set up environment variables**
```bash
cp .env.example .env
# Edit .env with your configuration
```

Required environment variables:
```env
VITE_API_URL=your_api_url
VITE_GITHUB_CLIENT_ID=your_github_client_id
VITE_SYNTAX_THEME=default
```

4. **Start development server**
```bash
npm run dev
# or
yarn dev
```

5. **Open your browser**
Navigate to `http://localhost:5173`

### Building for Production

```bash
npm run build
# or
yarn build
```

The production-ready files will be in the `dist` directory.

## 🛠️ Tech Stack

### Frontend Framework
- **React 18** - Modern UI library
- **TypeScript 5.3** - Type-safe JavaScript
- **Vite** - Fast build tool

### Code Editor
- **Prism.js** - Syntax highlighting
- **CodeMirror** - Code editor component
- **Monaco Editor** - Advanced code editing

### Routing & State
- **React Router 6** - Client-side routing
- **Zustand** - State management
- **React Query** - Server state caching

### UI & Styling
- **Tailwind CSS** - Utility-first CSS
- **Radix UI** - Accessible components
- **Lucide Icons** - Icon library
- **Framer Motion** - Animations

### Search & Data
- **Fuse.js** - Fuzzy search
- **IndexedDB** - Local storage
- **Axios** - HTTP client

## 📁 Project Structure

```
Code_vault/
├── src/
│   ├── components/       # Reusable UI components
│   │   ├── editor/      # Code editor components
│   │   ├── snippets/    # Snippet components
│   │   └── common/      # Common UI elements
│   ├── pages/           # Page components
│   ├── hooks/           # Custom React hooks
│   ├── services/        # API services
│   ├── stores/          # State management
│   ├── utils/           # Utility functions
│   ├── types/           # TypeScript types
│   └── config/          # Configuration files
├── public/              # Public static files
└── tests/              # Test files
```

## 🎯 Development Workflow

### For New Developers

1. **Understand the architecture**
   - Review component structure
   - Study state management patterns
   - Understand snippet data model
   - Review API integration

2. **Set up your environment**
   - Install VS Code with recommended extensions
   - Configure ESLint and Prettier
   - Set up Git hooks with Husky
   - Install React DevTools

3. **Start contributing**
   - Pick an issue from GitHub
   - Create a feature branch
   - Write tests for new features
   - Submit a pull request

4. **Follow best practices**
   - Write TypeScript with strict mode
   - Add JSDoc comments
   - Write unit tests
   - Follow component naming conventions

### For Content Creators

1. **Create your first snippet**
2. **Organize with tags and collections**
3. **Share snippets with team**
4. **Explore public snippets**
5. **Use search to find code**
6. **Export your snippet library**

## 🚢 Deployment

### Vercel (Recommended)
```bash
npm install -g vercel
vercel
```

### Netlify
```bash
npm run build
netlify deploy --prod --dir=dist
```

### Docker
```bash
docker build -t code-vault .
docker run -p 3000:3000 code-vault
```

### Environment Variables for Production
```env
VITE_API_URL=https://api.yourdomain.com
VITE_GITHUB_CLIENT_ID=production_client_id
VITE_SYNTAX_THEME=monokai
```

## 🧪 Testing

```bash
# Run all tests
npm run test

# Run tests in watch mode
npm run test:watch

# Generate coverage report
npm run test:coverage

# Run E2E tests
npm run test:e2e
```

## 🐛 Troubleshooting

### Syntax Highlighting Not Working
- Check Prism.js is loaded
- Verify language is supported
- Clear browser cache
- Check console for errors

### Search Not Finding Snippets
- Rebuild search index
- Check IndexedDB storage
- Verify search query syntax
- Clear local storage

### Editor Performance Issues
- Reduce number of open tabs
- Disable unnecessary extensions
- Clear editor cache
- Update to latest version

### Build Errors
- Delete `node_modules` and reinstall
- Clear Vite cache
- Verify Node.js version
- Check TypeScript errors

## 🤝 Contributing

We welcome contributions! Please read our [Contributing Guidelines](CONTRIBUTING.md).

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Resources & Documentation

- [React Documentation](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Vite Guide](https://vitejs.dev/guide/)
- [Prism.js Documentation](https://prismjs.com/)
- [CodeMirror Documentation](https://codemirror.net/)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [GitHub Gists API](https://docs.github.com/en/rest/gists)

## 📞 Support

- **GitHub Issues** - Report bugs and request features
- **Documentation** - Comprehensive user guides
- **Email Support** - support@codevault.com
- **Community Forum** - Join discussions
- **Discord** - Real-time chat support

## 🗺️ Roadmap

- [ ] Mobile apps (iOS & Android)
- [ ] AI-powered snippet suggestions
- [ ] Advanced code analysis
- [ ] Snippet marketplace
- [ ] Team analytics dashboard
- [ ] Integration with more IDEs

---

**Store your code, share your knowledge** 💎 | Built with ❤️ by the Code Vault Team
