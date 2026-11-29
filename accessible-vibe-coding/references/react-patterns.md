# Accessible patterns for React, Tailwind and shadcn/ui

The code for each rule in `SKILL.md`, in the stack most AI site builders start from (React, Tailwind CSS, shadcn/ui on Radix, lucide-react icons). Follow the project's own components and naming when they exist.

## 1. Buttons and links

```tsx
// Wrong: a div the keyboard can't reach and a screen reader can't name
<div className="cursor-pointer" onClick={save}>Save</div>

// Right
<Button onClick={save}>Save</Button>

// Navigation is a link, even when it looks like a button
<Button asChild><Link to="/pricing">See pricing</Link></Button>
```

A link with `href="#"` and an `onClick` is a button pretending to be a link. Use `Button`.

## 2. Icon-only buttons and links

```tsx
import { X, Menu } from "lucide-react";

<Button variant="ghost" size="icon" aria-label="Close" onClick={onClose}>
  <X aria-hidden="true" />
</Button>

// Or with visible-to-screen-readers-only text
<Button variant="ghost" size="icon" onClick={openMenu} aria-expanded={open} aria-controls="mobile-menu">
  <Menu aria-hidden="true" />
  <span className="sr-only">Menu</span>
</Button>

// Social links: name the destination, not the icon
<a href="https://www.linkedin.com/in/example" aria-label="LinkedIn">
  <Linkedin aria-hidden="true" />
</a>
```

On phones, give icon buttons at least `size-11` (44 px): `className="size-11"`.

## 3. Focus you can see

Keep the ring classes shadcn ships with, for example `focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2`. If you remove `outline` anywhere, add a ring in the same class list. A translucent ring (such as `ring-ring/50`) can fall below 3:1 on light backgrounds: check it, and use the solid colour if it fails.

For a custom clickable card, put the focus ring on the card's link, not on the `div`:

```tsx
<article className="relative rounded-lg border p-4 focus-within:ring-2 focus-within:ring-ring">
  <h3 className="font-semibold">
    <Link to={`/projects/${p.slug}`} className="after:absolute after:inset-0 focus:outline-none">
      {p.name}
    </Link>
  </h3>
  <p className="text-muted-foreground">{p.summary}</p>
</article>
```

## 4. Dialogs, menus, selects

Use the shadcn components; they trap focus in the dialog, close on Escape and return focus.

```tsx
<Dialog>
  <DialogTrigger asChild><Button>Edit profile</Button></DialogTrigger>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Edit profile</DialogTitle>          {/* required: it names the dialog */}
      <DialogDescription>Change your name and photo.</DialogDescription>
    </DialogHeader>
    …
  </DialogContent>
</Dialog>
```

If the design has no visible title, keep `DialogTitle` and hide it visually with `className="sr-only"`. Don't replace `Select` with a styled list of `div`s.

## 5. Images

```tsx
<img src={hero} alt="" />                                          // decorative or generated background
<img src={chart} alt="Sign-ups doubled from March to June" />     // says what it means here
<img src={avatar} alt="" /> <span>Ana López</span>                 // the name is already beside it
```

## 6. Page structure

```tsx
<>
  <a href="#main" className="sr-only focus:not-sr-only focus:absolute focus:left-4 focus:top-4 focus:z-50 focus:rounded focus:bg-background focus:px-4 focus:py-2">
    Skip to content
  </a>
  <header>…<nav aria-label="Main">…</nav></header>
  <main id="main" tabIndex={-1}>
    <h1>Plan your week</h1>
    <section aria-labelledby="features-title">
      <h2 id="features-title">Features</h2>
      …
    </section>
  </main>
  <footer>…</footer>
</>
```

`CardTitle` renders a `div` or an `h3` depending on the shadcn version. When cards sit under an `h2`, make their titles `h3` (`<CardTitle asChild><h3>…</h3></CardTitle>` if your version supports `asChild`, or a plain `h3` with the same classes).

Check `<html lang="en">` in `index.html` (or the root layout) matches the page's language.

## 7. Colour and contrast

Colours usually live as CSS variables in `src/index.css` (or `globals.css`) under `:root` and `.dark`. Check each text colour against each background it's used on, in both blocks:

- `--muted-foreground` on `--background`, `--muted` and `--card`
- `--primary-foreground` on `--primary` (buttons)
- placeholder text, disabled text that still has to be read, text over hero images

Targets: 4.5:1 for normal text, 3:1 for text at least 24 px (or 18.7 px bold), and 3:1 for input borders, focus rings and icons that mean something. If a brand colour fails, darken it for text and keep the bright one for large shapes. Don't guess by eye: compute the ratio, or say you couldn't.

## 8. Forms

With shadcn's `Form` (react-hook-form), `FormControl` already connects the label, the description and the error message:

```tsx
<FormField control={form.control} name="email" render={({ field }) => (
  <FormItem>
    <FormLabel>Email (required)</FormLabel>
    <FormControl><Input type="email" autoComplete="email" {...field} /></FormControl>
    <FormDescription>We'll send the receipt here.</FormDescription>
    <FormMessage />   {/* the error, as text beside the field */}
  </FormItem>
)} />
```

Without it:

```tsx
<Label htmlFor="email">Email (required)</Label>
<Input id="email" type="email" autoComplete="email" required
       aria-invalid={!!error} aria-describedby={error ? "email-error" : undefined} />
{error && <p id="email-error" className="text-sm text-destructive">{error}</p>}
```

A toast can confirm "Message sent", but an error the person has to fix belongs beside the field, and focus moves to the first field with an error when they submit. No CAPTCHA puzzles: use a honeypot field or a provider's invisible check.

## 9. Zoom and small screens

- Use `min-h-*` instead of `h-*` on anything holding text.
- Let rows wrap (`flex-wrap`) or stack (`flex-col sm:flex-row`) instead of squeezing.
- The viewport tag is `<meta name="viewport" content="width=device-width, initial-scale=1">` and nothing more.

## 10. Motion

```tsx
<div className="motion-safe:animate-fade-in">…</div>

// Framer Motion: respect the setting everywhere at once
<MotionConfig reducedMotion="user">…</MotionConfig>
```

```css
/* Smooth scrolling only for people who haven't asked for less motion */
@media (prefers-reduced-motion: no-preference) {
  html { scroll-behavior: smooth; }
}
```

shadcn's `Carousel` (Embla) doesn't autoplay unless you add the Autoplay plugin. If you add it, add a visible pause button too, and stop on hover and focus.

## 11. Announcing changes

```tsx
<p role="status" aria-live="polite" className="sr-only">{saving ? "Saving…" : saved ? "Saved" : ""}</p>
<p role="status">{results.length} results</p>
```

On every route change in a single-page app:

```tsx
useEffect(() => {
  document.title = `${pageTitle} | Site name`;
  document.querySelector<HTMLElement>("main h1, main")?.focus();
}, [location.pathname]);
```

The `h1` needs `tabIndex={-1}` to take focus (and no visible outline on it: `focus:outline-none` is fine here, because it isn't a control).

## 12. Links

```tsx
<a href="/guide.pdf" download>Download the setup guide (PDF, 2 MB)</a>
<a href="https://example.com" target="_blank" rel="noopener">
  Example docs<span className="sr-only"> (opens in a new tab)</span>
</a>
```
