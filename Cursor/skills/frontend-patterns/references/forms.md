# Forms

Default to **React Hook Form + Zod**. It handles validation, performance, accessibility, and TypeScript integration better than rolling your own.

## React Hook Form + Zod (Recommended)

```tsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const schema = z.object({
  name: z.string().min(1, "Name is required").max(200),
  email: z.string().email("Invalid email"),
  age: z.coerce.number().int().min(0).max(150).optional(),
});

type FormValues = z.infer<typeof schema>;

export function ProfileForm({ onSubmit }: { onSubmit: (v: FormValues) => Promise<void> }) {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<FormValues>({ resolver: zodResolver(schema) });

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <label>
        Name
        <input {...register("name")} aria-invalid={!!errors.name} />
        {errors.name && <span role="alert">{errors.name.message}</span>}
      </label>

      <label>
        Email
        <input type="email" {...register("email")} aria-invalid={!!errors.email} />
        {errors.email && <span role="alert">{errors.email.message}</span>}
      </label>

      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Saving…" : "Save"}
      </button>
    </form>
  );
}
```

Why this combination wins:

- **React Hook Form** uses uncontrolled inputs → minimal re-renders, fast on big forms
- **Zod** gives one schema for validation, types (`z.infer`), and runtime parsing of API responses
- Built-in support for async validation, field arrays, conditional fields, error focus

## Controlled Form Without Library (Small Cases Only)

```tsx
interface FormState {
  name: string;
  email: string;
}

export function ContactForm() {
  const [values, setValues] = useState<FormState>({ name: "", email: "" });
  const [errors, setErrors] = useState<Partial<Record<keyof FormState, string>>>({});

  const validate = (): boolean => {
    const next: typeof errors = {};
    if (!values.name.trim()) next.name = "Name is required";
    if (!/^[^@\s]+@[^@\s]+\.[^@\s]+$/.test(values.email)) next.email = "Invalid email";
    setErrors(next);
    return Object.keys(next).length === 0;
  };

  const submit = async (e: React.FormEvent) => {
    e.preventDefault();
    if (!validate()) return;
    await sendContact(values);
  };

  return (
    <form onSubmit={submit} noValidate>
      <input
        value={values.name}
        onChange={(e) => setValues((v) => ({ ...v, name: e.target.value }))}
      />
      {errors.name && <span role="alert">{errors.name}</span>}
      {/* ...other fields */}
      <button type="submit">Send</button>
    </form>
  );
}
```

Use this only when:
- The form has < 4 fields
- No async validation
- No nested/dynamic fields
- The project deliberately avoids extra dependencies

## Form Accessibility Checklist

- Every `<input>` has an associated `<label>` (wrap or `htmlFor`)
- Errors are announced — use `role="alert"` or `aria-live="polite"`
- Use `aria-invalid` on invalid inputs
- Disable submit while submitting; show progress
- `type="email"`, `type="tel"`, `type="number"` for the right keyboards on mobile
- `autocomplete="..."` on common fields (`name`, `email`, `current-password`, etc.)
- Submit button is `type="submit"`; non-submit buttons are `type="button"`

## Server-Side Validation

Always validate on the server with the **same schema**.

```ts
// shared/schemas.ts
export const profileSchema = z.object({ /* ... */ });

// server route handler
const data = profileSchema.parse(await request.json()); // throws on invalid input
```

Frontend validation is for UX, not security.
