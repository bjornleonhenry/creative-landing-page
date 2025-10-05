# Creative Landing Page

A fully interactive cyberpunk-themed landing page featuring a realistic terminal interface with Matrix-style code rain, functional commands, and dramatic system failure simulations.

## Preview

![Creative Landing Page](./public/creative-landing-page.png)

[Live Demo](https://creative-landing-page.bjornleonhenry.com)

## Features

- **Interactive Terminal** - Fully functional command interface with authentic responses
- **Matrix Code Rain** - Animated falling characters background effect
- **Real-time Clock** - Live UTC display in terminal header
- **System Crash Simulation** - Dramatic failure sequence with ASCII art
- **Responsive Design** - Optimized for all devices and screen sizes
- **Cyberpunk Aesthetic** - Authentic green-on-black terminal styling
- **Comprehensive Documentation** - Entire codebase is thoroughly commented for easy understanding

### Terminal Commands
- `help` - Display available commands
- `whoami` - Show user information with social links
- `time` - Display current date, time, and timezone
- `about` - Information about the project
- `clear` - Clear the terminal screen
- `scan` - Run intrusion detection sequence
- `trace` - Execute network trace to target host
- `access` - Attempt to access restricted protocols
- `flipthebits` - Trigger dramatic system failure

## Tech Stack

- **Framework**: Next.js 14
- **Language**: TypeScript
- **Styling**: Tailwind CSS v4
- **UI Components**: shadcn/ui
- **Icons**: Lucide React

## Getting Started

### Prerequisites

- Node.js 18+
- pnpm (recommended) or npm

### Installation

1. Clone the repository:
```bash
git clone https://github.com/bjornleonhenry/creative-landing-page.git
cd creative-landing-page
```

2. Install dependencies:
```bash
pnpm install
```

3. Run the development server:
```bash
pnpm dev
```

4. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

- `pnpm dev` - Start development server
- `pnpm build` - Build for production
- `pnpm start` - Start production server
- `pnpm lint` - Run ESLint

## Project Structure

```
creative-landing-page/
├── app/                    # Next.js app directory
│   ├── globals.css        # Global styles
│   ├── layout.tsx         # Root layout
│   └── page.tsx           # Main landing page
├── components/            # React components
│   ├── code-rain.tsx     # Matrix-style background animation
│   ├── hero-terminal.tsx # Interactive terminal component
│   ├── terminal-footer.tsx # Terminal footer
│   ├── terminal-header.tsx # Terminal header
│   └── ui/               # Reusable UI components
└── public/               # Static assets
```

## Code Documentation

The entire codebase features comprehensive inline comments explaining:
- Component architecture and functionality
- Animation timing and state management
- Terminal command processing logic
- Responsive design patterns
- Cyberpunk styling implementation

This makes the project ideal for learning modern React patterns, animation techniques, and terminal interface design.

## Perfect For

- Developers wanting a unique portfolio landing page
- Gaming or tech company websites
- Cyberpunk/retro-themed projects
- Interactive terminal demonstrations
- Learning modern React and animation patterns

## Customization

To customize this landing page:

1. Update the terminal commands in `components/hero-terminal.tsx`
2. Modify the color scheme in `tailwind.config.ts`
3. Replace the Matrix code rain characters in `components/code-rain.tsx`
4. Update the metadata in `app/layout.tsx`

## Deployment

This project is optimized for deployment on Vercel:

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Deploy automatically

## License

This project is open source and available under the [MIT License](LICENSE).

## Author

**Bjorn Leon Henry**
- Website: [bjornleonhenry.com](https://bjornleonhenry.com)
- GitHub: [@bjornleonhenry](https://github.com/bjornleonhenry)

---

Built with Next.js and deployed on Vercel