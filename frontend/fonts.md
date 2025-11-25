Best Practice: Custom Fonts in Next.js + Tailwind CSS v4

  The Right Way™

  1️⃣ Load Fonts in layout.tsx

  import { Inter, Paytone_One } from "next/font/google";

  const inter = Inter({
    variable: "--font-inter",
    subsets: ["latin"],
  });

  const paytone = Paytone_One({
    weight: "400",
    variable: "--font-paytone",
    subsets: ["latin"],
  });

  export default function RootLayout({ children }) {
    return (
      <html lang="en">
        <body className={`${inter.variable} ${paytone.variable}`}>
          {children}
        </body>
      </html>
    );
  }

  What this does: Creates CSS variables on <body> like --font-inter and --font-paytone

  ---
  2️⃣ Create Utility Classes in globals.css

  @import "tailwindcss";

  /* Set default font on body */
  @layer base {
    body {
      font-family: var(--font-inter), sans-serif;
    }
  }

  /* Create Tailwind utility classes */
  @layer utilities {
    .font-inter {
      font-family: var(--font-inter), sans-serif;
    }

    .font-paytone {
      font-family: var(--font-paytone), sans-serif;
    }
  }

  Key points:
  - ✅ Use @layer base for defaults
  - ✅ Use @layer utilities for utility classes
  - ✅ Always reference CSS variables: var(--font-name)
  - ✅ Include fallback fonts: sans-serif, serif, monospace

  ---
  3️⃣ Use in Components

  export default function HeroSection() {
    return (
      <h1 className="font-paytone text-4xl">
        Hello World
      </h1>
    );
  }

  ---
  🎯 Why This Works

  | Layer            | Priority | Purpose                                |
  |------------------|----------|----------------------------------------|
  | @layer base      | Lowest   | Default styles (body font)             |
  | @layer utilities | Highest  | Utility classes that override defaults |

  CSS Specificity: .font-paytone (class) beats body { font-family } (element) ✅

  ---
  🚨 Common Mistakes to Avoid

  ❌ DON'T hardcode font names:
  body {
    font-family: 'Inter', sans-serif; /* BAD */
  }

  ✅ DO use CSS variables:
  body {
    font-family: var(--font-inter), sans-serif; /* GOOD */
  }

  ❌ DON'T rely on tailwind.config.ts alone for custom fonts in Tailwind v4
  // This won't work reliably in Tailwind v4 with @import "tailwindcss"
  fontFamily: {
    paytone: ["var(--font-paytone)"], // Won't generate .font-paytone class
  }

  ✅ DO define utility classes manually in CSS:
  @layer utilities {
    .font-paytone { font-family: var(--font-paytone); }
  }

  ---
  📝 Quick Checklist

  - Load fonts in layout.tsx with variable option
  - Apply font variables to <body> via className
  - Set default font in @layer base
  - Create utility classes in @layer utilities
  - Use CSS variables (var(--font-name)) everywhere
  - Include fallback fonts

  Result: Fonts work perfectly, classes override defaults, and everything is maintainable! 🎨✨
