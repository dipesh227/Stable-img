# 🎨 ImgMakerAI

![Next.js](https://img.shields.io/badge/Next.js-15.0.2-black)
![React](https://img.shields.io/badge/React-19.0.0-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-5.7.3-blue)
![Prisma](https://img.shields.io/badge/Prisma-6.2.1-lightgrey)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.4-blue)
![License](https://img.shields.io/badge/License-MIT-green)

<div align="center">
  <a href="https://github.com/dipesh227">
    <img src="https://img.shields.io/github/followers/dipesh227?style=social" alt="Follow @dipesh227" />
  </a>
  <a href="https://github.com/dipesh227/imgmakerai">
    <img src="https://img.shields.io/github/stars/dipesh227/imgmakerai?style=social" alt="Star ImgMakerAI" />
  </a>
</div>

<div align="center">
  <h3>Created with 💝 by <a href="https://github.com/dipesh227">Dipesh Joshi</a></h3>
</div>

ImgMakerAI is a cutting-edge image generation platform that combines the power of AI with an intuitive user interface. Built with modern web technologies, it allows users to transform text descriptions into stunning visual content with just a few clicks.

## 🌟 Key Features

- 🎨 **Advanced AI Image Generation**
  - Transform text prompts into high-quality images
  - Multiple quality options (Normal, Low, Upscale)
  - Real-time generation progress
  - Instant preview

- 🎯 **User Experience**
  - Clean, modern interface
  - Responsive design for all devices
  - Seamless dark/light mode switching
  - Smooth animations and transitions
  - Real-time form validation

- 🔒 **Security & Authentication**
  - Secure NextAuth.js integration
  - Protected image generation routes
  - Session management
  - User-specific content handling

- 💾 **Image Management**
  - Multiple download quality options
  - Custom file naming
  - Efficient image caching
  - Quick download functionality

## 🛠️ Tech Stack

### Frontend
- **Framework:** Next.js 15 with App Router
- **UI Library:** React 19
- **Styling:** TailwindCSS with custom animations
- **Components:** Radix UI for accessible components
- **Animations:** Framer Motion for smooth transitions
- **Forms:** React Hook Form with Zod validation

### Backend
- **Database:** PostgreSQL with Prisma ORM
- **Authentication:** NextAuth.js v5 Beta
- **API:** Next.js API routes
- **Image Processing:** Pollinations.ai integration

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ (LTS recommended)
- pnpm (recommended) or npm
- PostgreSQL database

### Installation

1. Clone the repository:
```bash
git clone https://github.com/dipesh227/imgmakerai.git
cd imgmakerai
```

2. Install dependencies:
```bash
pnpm install
```

3. Set up environment variables:
```bash
cp .env.example .env.local
```

Configure your `.env.local`:
```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/imgmakerai"

# Authentication
AUTH_SECRET="your-auth-secret"
NEXTAUTH_URL="http://localhost:3000"

# Additional Settings (Optional)
NEXT_PUBLIC_APP_URL="http://localhost:3000"
```

4. Initialize the database:
```bash
pnpm prisma generate
pnpm prisma migrate dev
```

5. Start development server:
```bash
pnpm dev
```

Visit [http://localhost:3000](http://localhost:3000) to start generating images!

## 📁 Project Structure

```
imgmakerai/
├── prisma/                # Database configuration
│   └── schema.prisma     # Database schema
├── public/               # Static assets
├── src/
│   ├── app/             # Next.js app router pages
│   │   ├── api/         # API routes
│   │   ├── auth/        # Authentication pages
│   │   └── generatenow/ # Image generation page
│   ├── components/      # Reusable components
│   │   └── ui/         # UI components
│   ├── lib/            # Utility functions
│   └── utils/          # Helper functions
└── tailwind.config.ts   # TailwindCSS configuration
```

## 🎯 Features in Detail

### Image Generation
- Text-to-image conversion using advanced AI models
- Multiple quality options:
  - Normal: Standard quality, quick generation
  - Low: Faster generation, smaller file size
  - Upscale: Enhanced quality for professional use

### User Interface
- Modern, clean design with smooth transitions
- Responsive layout adapting to all screen sizes
- Interactive elements with loading states
- Error handling with user-friendly messages

### Authentication
- Secure user authentication
- Protected routes and API endpoints
- Session-based access control
- Seamless login/logout experience

## 🚀 Deployment

### Vercel Deployment

1. Fork the repository
2. Create a new project on [Vercel](https://vercel.com)
3. Connect your forked repository
4. Configure environment variables
5. Deploy!

### Manual Deployment

1. Build the application:
```bash
pnpm build
```

2. Start the production server:
```bash
pnpm start
```

## 👤 Author

**Dipesh Joshi**
- GitHub: [@dipesh227](https://github.com/dipesh227)
- Portfolio: [View Portfolio](https://github.com/dipesh227?tab=repositories)

## 🤝 Contributing

Contributions are always welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) for ways to get started.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙌 Acknowledgments

- [Next.js](https://nextjs.org/) - The React Framework
- [Prisma](https://www.prisma.io/) - Modern Database ORM
- [TailwindCSS](https://tailwindcss.com/) - Utility-first CSS
- [NextAuth.js](https://next-auth.js.org/) - Authentication
- [Radix UI](https://www.radix-ui.com/) - Accessible Components
- [Pollinations.ai](https://pollinations.ai) - AI Image Generation

## 📞 Contact

Dipesh Joshi - [@dipesh227](https://github.com/dipesh227)

Project Link: [https://github.com/dipesh227/imgmakerai](https://github.com/dipesh227/imgmakerai)

---
<div align="center">
  <p>If you found this project interesting, please consider giving it a ⭐️!</p>
  <p>Made with ❤️ by <a href="https://github.com/dipesh227">Dipesh Joshi</a></p>
</div>

