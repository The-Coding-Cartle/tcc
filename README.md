# ytp — Hybrid Habit Tracker + To-Do (Dark Neon / Cyberpunk Minimalist)

## High-Level Vision: Home Screen
The **Home** screen is a unified **Hybrid Dashboard** that blends daily habits with one-time tasks into a single, focused command center. A glassmorphism header shows today’s date, a quick-add bar, and the user’s **Habit Strength** power meter (a neon health bar that evolves with 30-day consistency). Beneath it, the layout splits into:

- **Left Column: Habit Stream** — A vertical list of “elastic” habits with three completion tiers (**Mini / Plus / Elite**) and a subtle neon glow that intensifies with tier selection. Anchored habit stacks appear as “After [Anchor], do [Stacked Task]” chips with a link icon.
- **Right Column: Smart To-Do Matrix** — An Eisenhower Matrix (Urgent/Important) with tasks that shift from cyan to hot pink as they decay past due. Completed tasks collapse into a low-opacity stack with a micro-animate “pulse” on completion.
- **Bottom Strip: Daily Focus** — A horizontal scroller of spotlight items (top habits/tasks), optimized for quick marking and dopamine-friendly feedback.

The screen balances minimalism and a high-contrast neon aesthetic: deep charcoal (#0a0a0a) foundation, glowing borders for active tasks, and micro-animations (soft pulses, scale-up on completion, and hover glows) to reinforce behavioral momentum without clutter.

---

## Suggested Tech Stack
- **Frontend:** Next.js (React) + TypeScript + Tailwind CSS
- **UI & Motion:** Framer Motion for micro-animations, Radix UI for accessible primitives
- **Backend & Auth:** Supabase (Postgres + Row Level Security + Auth)
- **State & Data:** TanStack Query + Zustand (lightweight state)
- **Analytics:** PostHog (behavior insights, habit adherence)
- **Notifications:** Novu or Supabase Edge Functions + cron

---

## Database Schema (Core Tables)
**Users**
- `id` (uuid, pk), `email`, `created_at`

**Habits**
- `id` (uuid, pk), `user_id` (fk), `title`, `description`, `category_color` (enum: cyan/green/pink), `created_at`, `archived`

**Habit_Tiers**
- `id` (uuid, pk), `habit_id` (fk), `tier` (enum: mini/plus/elite), `target_value` (int), `reward_label` (text)

**Habit_Completions**
- `id` (uuid, pk), `habit_id` (fk), `completed_at` (timestamp), `tier` (enum), `score_delta` (int)

**Habit_Stacks**
- `id` (uuid, pk), `habit_id` (fk), `anchor_habit_id` (fk) — supports “After X, do Y” logic

**Tasks**
- `id` (uuid, pk), `user_id` (fk), `title`, `notes`, `due_at`, `completed_at`, `importance` (bool), `urgency` (bool), `created_at`

**Task_Decay**
- `id` (uuid, pk), `task_id` (fk), `decay_state` (enum: fresh/warning/overdue), `updated_at`

**Habit_Strength**
- `id` (uuid, pk), `habit_id` (fk), `power_level` (int), `rolling_30d_score` (int), `updated_at`

---

## UI Component Breakdown (Dark Neon Dashboard)
1. **Glass Header Bar** — date, quick-add, global filters, habit strength meter.
2. **Habit Stream** — elastic habit cards with tier toggles and glowing borders.
3. **Habit Stack Anchors** — linked chips showing “After [Anchor], do [Task].”
4. **Eisenhower Matrix** — 2x2 grid for task prioritization.
5. **Task Decay Indicator** — color shift or border glow based on due status.
6. **Daily Focus Carousel** — quick-mark strip for top priorities.
7. **Neon Toasts & Micro-Animations** — completion glow, pulse on win, subtle haptics.

---

## Starter React Component: Neon Habit Card (Tailwind)
```tsx
import React from "react";

type CompletionTier = "mini" | "plus" | "elite";

const glowMap: Record<CompletionTier, string> = {
  mini: "shadow-[0_0_12px_rgba(0,255,255,0.35)] border-cyan-400/60",
  plus: "shadow-[0_0_18px_rgba(173,255,47,0.5)] border-lime-400/70",
  elite: "shadow-[0_0_24px_rgba(255,20,147,0.6)] border-pink-400/80",
};

interface NeonHabitCardProps {
  title: string;
  tier: CompletionTier;
  description?: string;
}

export function NeonHabitCard({ title, tier, description }: NeonHabitCardProps) {
  return (
    <div
      className={[
        "rounded-2xl border bg-white/5 backdrop-blur-md",
        "p-4 text-white transition-all duration-300",
        "hover:scale-[1.01] hover:shadow-[0_0_28px_rgba(0,255,255,0.25)]",
        glowMap[tier],
      ].join(" ")}
    >
      <div className="flex items-center justify-between">
        <h3 className="text-lg font-semibold tracking-wide">{title}</h3>
        <span className="text-xs uppercase text-white/60">{tier}</span>
      </div>
      {description ? (
        <p className="mt-2 text-sm text-white/70">{description}</p>
      ) : null}
    </div>
  );
}
```
