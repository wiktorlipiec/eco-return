# EcoReturn

EcoReturn is a web application designed to support consumers in the process of returning deposit packaging (plastic bottles, glass, beverage cartons). With the introduction of the new deposit system in Poland, this application solves the problem of managing, segregating, and finding return points.

The product focuses on a trust-based model where users register their packaging and mark it as returned, building a recycling habit without the need for technical integration with shop systems.

## Project Description

As ecological awareness grows along with new legal regulations, consumers face several challenges:
- Lack of knowledge about which packages are subject to a deposit.
- Difficulty tracking collected packaging at home.
- Dispersed information about return point locations.
- Lack of gratification for pro-ecological behavior.

**EcoReturn** addresses these issues through a digital packaging registry, AI-powered identification, and a centralized database of return points.

## Tech Stack

### Frontend
- **Framework:** [Astro 5](https://astro.build/) - For high performance and static content.
- **UI Library:** [React 19](https://react.dev/) - For interactive components.
- **Language:** [TypeScript 5](https://www.typescriptlang.org/) - For static typing.
- **Styling:** [Tailwind CSS 4](https://tailwindcss.com/) & [Shadcn/ui](https://ui.shadcn.com/).

### Backend & Services
- **Backend-as-a-Service:** [Supabase](https://supabase.com/) (PostgreSQL, Auth, RLS).
- **AI/ML:** [OpenRouter.ai](https://openrouter.ai/) (Accessing models like GPT-4o-mini).

### Infrastructure
- **CI/CD:** GitHub Actions.
- **Hosting:** DigitalOcean (Docker).

## Getting Started Locally

Follow these instructions to get a copy of the project up and running on your local machine.

### Prerequisites

- **Node.js**: Version `22.14.0` or higher (checked via `.nvmrc`).
- **npm** or **pnpm**.

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/ecoreturn.git
   cd ecoreturn
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Configuration**
   Create a `.env` file in the root directory. You will need credentials for Supabase and OpenRouter.
   ```env
   PUBLIC_SUPABASE_URL=your_supabase_url
   PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
   OPENROUTER_API_KEY=your_openrouter_key
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

   The application should now be running at `http://localhost:4321`.

## Available Scripts

In the project directory, you can run the following commands:

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the local development server. |
| `npm run build` | Builds the production application to `./dist`. |
| `npm run preview` | Previews the build locally. |
| `npm run lint` | Runs ESLint to check for code quality issues. |
| `npm run lint:fix` | Runs ESLint and automatically fixes issues. |
| `npm run format` | Formats code using Prettier. |

## Project Scope (MVP)

The Minimum Viable Product includes the following features:

- **Authentication**: User registration and login via Email/Password (Supabase Auth).
- **AI Scanning**: Analyze photos of packaging to identify type (Bottle, Can, etc.) using GPT-4o-mini.
- **Package Management**: Add, edit, delete, and list packaging with status tracking (Pending, Returned).
- **Return Points**: Searchable list of shops and return points filtered by city/chain.
- **Dashboard**: Simple statistics of returned items.

## Project Status

🚧 **In Development**

This project is currently in the MVP (Minimum Viable Product) phase.

## License

This project is licensed under the MIT License.
