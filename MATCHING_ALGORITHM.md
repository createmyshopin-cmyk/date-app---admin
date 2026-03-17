# Matching Algorithm

> **Status:** Planning
> **Last updated:** 2026-03-17
> **Stack:** Supabase (PostgreSQL + pgvector + PostGIS) + Expo SDK 54 + Next.js 16.1

---

## Table of Contents

- [Overview](#overview)
- [Score Formula](#score-formula)
- [Signal 1 — Distance Score](#signal-1--distance-score)
- [Signal 2 — Activity Score](#signal-2--activity-score)
- [Signal 3 — Interest Overlap Score](#signal-3--interest-overlap-score)
- [Signal 4 — Profile Compatibility Score](#signal-4--profile-compatibility-score)
- [Signal 5 — Boost Multiplier](#signal-5--boost-multiplier)
- [Signal 6 — AI Embedding Similarity](#signal-6--ai-embedding-similarity)
- [Hard Filters (Applied Before Scoring)](#hard-filters-applied-before-scoring)
- [Soft Filters (Applied After Scoring)](#soft-filters-applied-after-scoring)
- [Full SQL Query](#full-sql-query)
- [Supabase Edge Function](#supabase-edge-function)
- [Mutual Match Logic](#mutual-match-logic)
- [Women-First Rule](#women-first-rule)
- [Match Expiry Logic](#match-expiry-logic)
- [Anti-Ghost Algorithm](#anti-ghost-algorithm)
- [Premium vs Free Discovery](#premium-vs-free-discovery)
- [Caching Strategy](#caching-strategy)
- [Kerala-Specific Signals](#kerala-specific-signals)
- [Performance Optimizations](#performance-optimizations)
- [Testing the Algorithm](#testing-the-algorithm)

---

## Overview

The discovery feed is a **weighted scoring engine** that ranks candidate profiles
for each user. Every time a user opens the app or scrolls to the next batch,
a ranked list of 20 profiles is returned based on 6 signals.

```
Raw candidates
     │
     ▼
Hard filters (remove ineligible)
     │
     ▼
Score each candidate (6 signals)
     │
     ▼
Apply soft filters (demote low quality)
     │
     ▼
Sort by final_score DESC
     │
     ▼
Return top 20 profiles
```

---

## Score Formula

```
final_score = (
  distance_score    * 0.30 +
  activity_score    * 0.20 +
  interest_overlap  * 0.20 +
  compatibility     * 0.15 +
  ai_similarity     * 0.10 +
  boost_multiplier  * 0.05
) * quality_penalty
```

### Weight rationale

| Signal | Weight | Why |
|---|---|---|
| Distance | 30% | Users strongly prefer nearby people |
| Activity | 20% | Active users = better experience |
| Interest overlap | 20% | Core matching signal |
| Compatibility | 15% | Cultural fit (Kerala-specific fields) |
| AI similarity | 10% | Deep semantic matching via embeddings |
| Boost | 5% | Paid signal — should not dominate |
| Quality penalty | Multiplier | Penalises incomplete profiles |

---

## Signal 1 — Distance Score

Score between `0.0` and `1.0` based on straight-line distance using PostGIS.

```sql
-- Distance in km using PostGIS ST_Distance
distance_km = ST_Distance(
  candidate.location::geography,
  current_user.location::geography
) / 1000

-- Scoring curve (inverse exponential decay)
distance_score =
  CASE
    WHEN distance_km <= 5   THEN 1.00
    WHEN distance_km <= 15  THEN 0.90
    WHEN distance_km <= 30  THEN 0.75
    WHEN distance_km <= 50  THEN 0.55
    WHEN distance_km <= 100 THEN 0.30
    WHEN distance_km <= 200 THEN 0.10
    ELSE                         0.02
  END
```

### TypeScript equivalent (for client-side preview)

```typescript
function distanceScore(km: number): number {
  if (km <= 5)   return 1.00
  if (km <= 15)  return 0.90
  if (km <= 30)  return 0.75
  if (km <= 50)  return 0.55
  if (km <= 100) return 0.30
  if (km <= 200) return 0.10
  return 0.02
}
```

---

## Signal 2 — Activity Score

Rewards profiles that are recently active. Ghosted profiles rank lower.

```sql
hours_since_active = EXTRACT(EPOCH FROM (NOW() - candidate.last_active)) / 3600

activity_score =
  CASE
    WHEN hours_since_active <= 1    THEN 1.00   -- active in last hour
    WHEN hours_since_active <= 6    THEN 0.90   -- active today
    WHEN hours_since_active <= 24   THEN 0.75   -- active yesterday
    WHEN hours_since_active <= 72   THEN 0.50   -- active this week
    WHEN hours_since_active <= 168  THEN 0.25   -- active this week
    WHEN hours_since_active <= 720  THEN 0.10   -- active this month
    ELSE                                 0.01   -- dormant account
  END
```

### Update `last_active` strategy (Expo)

```typescript
// hooks/useActivityPing.ts
import { useEffect } from 'react'
import { AppState } from 'react-native'
import { supabase } from '@/lib/supabase'

export function useActivityPing(userId: string) {
  useEffect(() => {
    const update = () =>
      supabase
        .from('profiles')
        .update({ last_active: new Date().toISOString() })
        .eq('id', userId)

    // Ping on foreground
    const sub = AppState.addEventListener('change', state => {
      if (state === 'active') update()
    })

    // Ping every 5 minutes while app open
    const interval = setInterval(update, 5 * 60 * 1000)

    return () => {
      sub.remove()
      clearInterval(interval)
    }
  }, [userId])
}
```

---

## Signal 3 — Interest Overlap Score

Counts shared interests from `profile_interests` table.

```sql
-- Count shared interest tags
shared_interests = (
  SELECT COUNT(*)
  FROM profile_interests pi1
  JOIN profile_interests pi2
    ON pi1.interest_id = pi2.interest_id
  WHERE pi1.profile_id = current_user.id
    AND pi2.profile_id = candidate.id
)

total_user_interests = (
  SELECT COUNT(*) FROM profile_interests
  WHERE profile_id = current_user.id
)

-- Jaccard-style overlap score
interest_overlap = LEAST(shared_interests::float / GREATEST(total_user_interests, 1), 1.0)
```

### Interest categories used

```typescript
// packages/shared/constants/interests.ts
export const INTEREST_CATEGORIES = {
  lifestyle: [
    { id: 1, name: 'Travel',    emoji: '✈️' },
    { id: 2, name: 'Cooking',   emoji: '🍳' },
    { id: 3, name: 'Fitness',   emoji: '💪' },
    { id: 4, name: 'Yoga',      emoji: '🧘' },
    { id: 5, name: 'Reading',   emoji: '📚' },
  ],
  entertainment: [
    { id: 6,  name: 'Movies',   emoji: '🎬' },
    { id: 7,  name: 'Music',    emoji: '🎵' },
    { id: 8,  name: 'Gaming',   emoji: '🎮' },
    { id: 9,  name: 'Cricket',  emoji: '🏏' },
    { id: 10, name: 'Art',      emoji: '🎨' },
  ],
  kerala_specific: [
    { id: 11, name: 'Kathakali',     emoji: '💃' },
    { id: 12, name: 'Onam',          emoji: '🌸' },
    { id: 13, name: 'Backwaters',    emoji: '🚣' },
    { id: 14, name: 'Kerala food',   emoji: '🍛' },
    { id: 15, name: 'Temple visits', emoji: '🛕' },
  ],
  food: [
    { id: 16, name: 'Vegan',         emoji: '🥗' },
    { id: 17, name: 'Pescatarian',   emoji: '🐟' },
    { id: 18, name: 'Street food',   emoji: '🌮' },
  ],
}
```

---

## Signal 4 — Profile Compatibility Score

Kerala/India specific fields that increase compatibility when they align with
the current user's **stated preferences** (set in discovery filters).

```sql
-- Each matching field adds points, normalised to 0.0–1.0
compatibility_score = (
  religion_match    * 0.35 +   -- highest weight (matrimonial context)
  community_match   * 0.25 +   -- caste/community if preference set
  mother_tongue     * 0.20 +   -- Malayalam, Tamil, etc.
  star_compatibility * 0.10 +  -- nakshatra compatibility
  education_match   * 0.10
) / 1.0

-- religion_match:
--   1.0 if candidate.religion matches user preference
--   0.5 if user preference is "open"
--   0.0 if hard mismatch and user has strict preference

-- community_match:
--   only scored if user explicitly set community preference
--   1.0 = exact match, 0.7 = same broad group, 0.0 = mismatch

-- star_compatibility:
--   based on traditional Jyotisha nakshatra compatibility matrix
--   10-point porutham score → normalised 0.0–1.0
```

### Nakshatra compatibility matrix (Kerala Jyotisha)

```typescript
// packages/shared/utils/nakshatraCompatibility.ts

// 27 nakshatras — traditional porutham scoring
// Score 0-10, normalised to 0.0-1.0
const NAKSHATRA_LIST = [
  'Ashwini', 'Bharani', 'Krittika', 'Rohini', 'Mrigashira',
  'Ardra', 'Punarvasu', 'Pushya', 'Ashlesha', 'Magha',
  'Purva Phalguni', 'Uttara Phalguni', 'Hasta', 'Chitra', 'Swati',
  'Vishakha', 'Anuradha', 'Jyeshtha', 'Mula', 'Purva Ashadha',
  'Uttara Ashadha', 'Shravana', 'Dhanishtha', 'Shatabhisha',
  'Purva Bhadrapada', 'Uttara Bhadrapada', 'Revati',
  // Kerala-specific: Thiruvonam, Chithira, Atham etc (Malayalam names)
]

export function getNakshatraScore(star1: string, star2: string): number {
  // Dina Porutham: based on day count between nakshatras
  const idx1 = NAKSHATRA_LIST.indexOf(star1)
  const idx2 = NAKSHATRA_LIST.indexOf(star2)
  if (idx1 === -1 || idx2 === -1) return 0.5 // unknown = neutral

  const diff = Math.abs(idx1 - idx2) % 9
  const dinaScore = [2, 0, 2, 2, 2, 1, 1, 1, 2][diff] // traditional scoring
  return dinaScore / 2 // normalise 0–1
}
```

> **Note:** Nakshatra matching is optional and only applied when both users
> have their star set. Users can toggle this off in preferences.

---

## Signal 5 — Boost Multiplier

Paid feature — active boost raises profile visibility for 30 minutes.

```sql
boost_multiplier =
  CASE
    WHEN EXISTS (
      SELECT 1 FROM boosts
      WHERE user_id = candidate.id
        AND started_at <= NOW()
        AND ends_at >= NOW()
    ) THEN 3.0   -- 3x score during boost (not 10x — too aggressive)
    ELSE 1.0
  END

-- Applied as: final_score = base_score * boost_multiplier
```

### Why 3x not 10x

A 10x multiplier completely overrides organic signals — every boosted profile
would sit at the top regardless of match quality. 3x gives meaningful visibility
lift while keeping strong organic matches competitive.

---

## Signal 6 — AI Embedding Similarity

Uses `pgvector` cosine similarity on OpenAI `text-embedding-3-small` vectors
generated from each user's bio + interests combined text.

### Generate embeddings (Edge Function)

```typescript
// supabase/functions/generate-embedding/index.ts
import OpenAI from 'https://esm.sh/openai@4'

const openai = new OpenAI({ apiKey: Deno.env.get('OPENAI_API_KEY') })

Deno.serve(async (req) => {
  const { user_id } = await req.json()

  // Fetch profile text
  const { data: profile } = await supabase
    .from('profiles')
    .select('bio, religion, profession, education')
    .eq('id', user_id)
    .single()

  const { data: interests } = await supabase
    .from('profile_interests')
    .select('interests(name)')
    .eq('profile_id', user_id)

  // Combine into single text
  const text = [
    profile.bio,
    profile.religion,
    profile.profession,
    profile.education,
    interests.map(i => i.interests.name).join(', ')
  ].filter(Boolean).join('. ')

  // Generate embedding
  const response = await openai.embeddings.create({
    model: 'text-embedding-3-small',  // 1536 dimensions
    input: text,
  })

  const vector = response.data[0].embedding

  // Store in profiles table
  await supabase
    .from('profiles')
    .update({ interests_vector: vector })
    .eq('id', user_id)

  return new Response(JSON.stringify({ success: true }))
})
```

### Query using pgvector cosine similarity

```sql
-- In the discovery feed query
ai_similarity = 1 - (
  candidate.interests_vector <=> current_user_vector
)
-- <=> is cosine distance operator in pgvector
-- 1 - cosine_distance = cosine similarity (0.0 to 1.0)
```

### When to regenerate embeddings

- On profile creation
- When bio is updated
- When interests are changed
- Debounce: max once per 10 minutes per user

---

## Hard Filters (Applied Before Scoring)

These are non-negotiable eliminations. No profile passes through if any
hard filter fails.

```sql
WHERE
  -- Basic eligibility
  candidate.id != current_user.id
  AND candidate.is_active = true
  AND candidate.onboarding_complete = true

  -- Not already swiped
  AND candidate.id NOT IN (
    SELECT swiped_id FROM swipes WHERE swiper_id = current_user.id
  )

  -- Not blocked (either direction)
  AND candidate.id NOT IN (
    SELECT blocked_id FROM blocks WHERE blocker_id = current_user.id
  )
  AND current_user.id NOT IN (
    SELECT blocked_id FROM blocks WHERE blocker_id = candidate.id
  )

  -- Gender preference
  AND candidate.gender = current_user.preference_gender
  -- (or 'any' if user set no preference)

  -- Age range preference
  AND candidate.age BETWEEN current_user.pref_age_min
                        AND current_user.pref_age_max

  -- Distance hard cap (user's max distance setting)
  AND ST_Distance(
    candidate.location::geography,
    current_user.location::geography
  ) / 1000 <= current_user.pref_distance_km

  -- Must have at least 1 photo
  AND EXISTS (
    SELECT 1 FROM photos
    WHERE user_id = candidate.id AND is_primary = true
  )
```

---

## Soft Filters (Applied After Scoring)

These don't eliminate profiles but apply a **quality penalty multiplier**
that reduces the final score.

```sql
quality_penalty = 1.0

-- Incomplete profile penalty
* CASE WHEN profile_completion_pct < 50 THEN 0.6 ELSE 1.0 END

-- No bio penalty
* CASE WHEN bio IS NULL OR LENGTH(bio) < 20 THEN 0.8 ELSE 1.0 END

-- Unverified photo penalty
* CASE WHEN is_photo_verified = false THEN 0.9 ELSE 1.0 END

-- Dormant account soft penalty (different from hard filter)
* CASE
    WHEN last_active < NOW() - INTERVAL '30 days' THEN 0.3
    WHEN last_active < NOW() - INTERVAL '7 days'  THEN 0.7
    ELSE 1.0
  END
```

### Profile completion percentage

```typescript
// packages/shared/utils/profileCompletion.ts
export function getProfileCompletion(profile: Profile): number {
  const fields = [
    profile.bio,
    profile.profession,
    profile.education,
    profile.religion,
    profile.height,
    profile.drinking,
    profile.smoking,
    profile.dating_goal,
    profile.mother_tongue,
  ]
  const photos = profile.photos?.length ?? 0
  const interests = profile.interests?.length ?? 0

  const fieldScore   = (fields.filter(Boolean).length / fields.length) * 60
  const photoScore   = Math.min(photos / 3, 1) * 25   // max at 3 photos
  const interestScore = Math.min(interests / 5, 1) * 15  // max at 5 interests

  return Math.round(fieldScore + photoScore + interestScore)
}
```

---

## Full SQL Query

```sql
-- Discovery feed for :current_user_id
-- Returns 20 ranked profiles

WITH current_user AS (
  SELECT
    id,
    location,
    pref_gender,
    pref_age_min,
    pref_age_max,
    pref_distance_km,
    pref_religion,
    pref_community,
    interests_vector,
    age
  FROM profiles
  WHERE id = :current_user_id
),

candidates AS (
  SELECT p.*
  FROM profiles p, current_user cu
  WHERE
    p.id != cu.id
    AND p.is_active = true
    AND p.onboarding_complete = true
    AND (cu.pref_gender = 'any' OR p.gender = cu.pref_gender)
    AND p.age BETWEEN cu.pref_age_min AND cu.pref_age_max
    AND ST_Distance(p.location::geography, cu.location::geography) / 1000
        <= cu.pref_distance_km
    AND p.id NOT IN (SELECT swiped_id FROM swipes WHERE swiper_id = cu.id)
    AND p.id NOT IN (SELECT blocked_id FROM blocks WHERE blocker_id = cu.id)
    AND cu.id NOT IN (SELECT blocked_id FROM blocks WHERE blocker_id = p.id)
    AND EXISTS (SELECT 1 FROM photos WHERE user_id = p.id AND is_primary = true)
),

scored AS (
  SELECT
    c.*,

    -- Signal 1: Distance score
    CASE
      WHEN ST_Distance(c.location::geography, cu.location::geography)/1000 <= 5   THEN 1.00
      WHEN ST_Distance(c.location::geography, cu.location::geography)/1000 <= 15  THEN 0.90
      WHEN ST_Distance(c.location::geography, cu.location::geography)/1000 <= 30  THEN 0.75
      WHEN ST_Distance(c.location::geography, cu.location::geography)/1000 <= 50  THEN 0.55
      WHEN ST_Distance(c.location::geography, cu.location::geography)/1000 <= 100 THEN 0.30
      ELSE 0.10
    END AS distance_score,

    -- Signal 2: Activity score
    CASE
      WHEN c.last_active >= NOW() - INTERVAL '1 hour'  THEN 1.00
      WHEN c.last_active >= NOW() - INTERVAL '6 hours' THEN 0.90
      WHEN c.last_active >= NOW() - INTERVAL '1 day'   THEN 0.75
      WHEN c.last_active >= NOW() - INTERVAL '3 days'  THEN 0.50
      WHEN c.last_active >= NOW() - INTERVAL '7 days'  THEN 0.25
      WHEN c.last_active >= NOW() - INTERVAL '30 days' THEN 0.10
      ELSE 0.01
    END AS activity_score,

    -- Signal 3: Interest overlap
    LEAST(
      (SELECT COUNT(*)::float
       FROM profile_interests pi1
       JOIN profile_interests pi2 ON pi1.interest_id = pi2.interest_id
       WHERE pi1.profile_id = cu.id AND pi2.profile_id = c.id
      ) / GREATEST(
        (SELECT COUNT(*)::float FROM profile_interests WHERE profile_id = cu.id),
        1
      ), 1.0
    ) AS interest_overlap,

    -- Signal 4: Compatibility (simplified religion match)
    CASE
      WHEN cu.pref_religion IS NULL THEN 0.5
      WHEN c.religion = cu.pref_religion THEN 1.0
      ELSE 0.2
    END AS compatibility_score,

    -- Signal 5: Boost
    CASE
      WHEN EXISTS (
        SELECT 1 FROM boosts
        WHERE user_id = c.id AND starts_at <= NOW() AND ends_at >= NOW()
      ) THEN 3.0
      ELSE 1.0
    END AS boost_multiplier,

    -- Signal 6: AI similarity
    CASE
      WHEN c.interests_vector IS NOT NULL AND cu.interests_vector IS NOT NULL
      THEN 1 - (c.interests_vector <=> cu.interests_vector)
      ELSE 0.5
    END AS ai_similarity,

    -- Quality penalty
    (
      CASE WHEN c.bio IS NULL OR LENGTH(c.bio) < 20 THEN 0.8 ELSE 1.0 END *
      CASE WHEN c.is_photo_verified = false THEN 0.9 ELSE 1.0 END *
      CASE
        WHEN c.last_active < NOW() - INTERVAL '30 days' THEN 0.3
        WHEN c.last_active < NOW() - INTERVAL '7 days'  THEN 0.7
        ELSE 1.0
      END
    ) AS quality_penalty

  FROM candidates c, current_user cu
)

SELECT
  *,
  (
    distance_score   * 0.30 +
    activity_score   * 0.20 +
    interest_overlap * 0.20 +
    compatibility_score * 0.15 +
    ai_similarity    * 0.10 +
    LEAST(boost_multiplier - 1, 1.0) * 0.05
  ) * quality_penalty AS final_score

FROM scored
ORDER BY final_score DESC
LIMIT 20
OFFSET :page * 20;
```

---

## Supabase Edge Function

```typescript
// supabase/functions/discovery-feed/index.ts

import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

const supabase = createClient(
  Deno.env.get('SUPABASE_URL')!,
  Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
)

Deno.serve(async (req) => {
  const { user_id, page = 0 } = await req.json()

  // Check cache first
  const cacheKey = `feed:${user_id}:${page}`
  const { data: cached } = await supabase
    .from('feed_cache')
    .select('profiles, created_at')
    .eq('cache_key', cacheKey)
    .single()

  if (cached && new Date(cached.created_at) > new Date(Date.now() - 5 * 60 * 1000)) {
    return new Response(JSON.stringify({ profiles: cached.profiles, cached: true }))
  }

  // Run scoring query
  const { data: profiles, error } = await supabase.rpc(
    'get_discovery_feed',
    { current_user_id: user_id, page_offset: page }
  )

  if (error) {
    return new Response(JSON.stringify({ error: error.message }), { status: 500 })
  }

  // Cache result for 5 minutes
  await supabase.from('feed_cache').upsert({
    cache_key: cacheKey,
    user_id,
    profiles,
    created_at: new Date().toISOString()
  })

  return new Response(JSON.stringify({ profiles, cached: false }))
})
```

---

## Mutual Match Logic

```typescript
// supabase/functions/check-mutual-match/index.ts

Deno.serve(async (req) => {
  const { swiper_id, swiped_id, direction } = await req.json()

  // Only check on 'like' or 'super'
  if (direction === 'nope') {
    return new Response(JSON.stringify({ match: false }))
  }

  // Check if swiped user already liked swiper
  const { data: mutualLike } = await supabase
    .from('swipes')
    .select('id, direction')
    .eq('swiper_id', swiped_id)
    .eq('swiped_id', swiper_id)
    .in('direction', ['like', 'super'])
    .single()

  if (!mutualLike) {
    return new Response(JSON.stringify({ match: false }))
  }

  // Determine who must make first move (women-first rule)
  const { data: user1 } = await supabase
    .from('profiles')
    .select('gender')
    .eq('id', swiper_id)
    .single()

  const { data: user2 } = await supabase
    .from('profiles')
    .select('gender')
    .eq('id', swiped_id)
    .single()

  let first_move_gender: string | null = null
  let expires_at: string | null = null

  const isHeteroMatch =
    (user1.gender === 'woman' && user2.gender === 'man') ||
    (user1.gender === 'man'   && user2.gender === 'woman')

  if (isHeteroMatch) {
    // Woman must send first message within 24 hours
    first_move_gender = 'woman'
    expires_at = new Date(Date.now() + 24 * 60 * 60 * 1000).toISOString()
  }
  // Same-gender: no expiry, either can message

  // Create match
  const { data: match } = await supabase
    .from('matches')
    .insert({
      user1_id: swiper_id,
      user2_id: swiped_id,
      matched_at: new Date().toISOString(),
      expires_at,
      first_move_gender,
      is_active: true,
    })
    .select()
    .single()

  // Send push notifications to both users
  await Promise.all([
    sendMatchNotification(swiper_id, swiped_id, match.id),
    sendMatchNotification(swiped_id, swiper_id, match.id),
  ])

  return new Response(JSON.stringify({ match: true, match_id: match.id }))
})
```

---

## Women-First Rule

```typescript
// packages/shared/utils/matchRules.ts

export type FirstMoveStatus =
  | 'waiting_for_woman'     // hetero match, woman hasn't messaged yet
  | 'woman_messaged'        // first message sent, both can chat freely
  | 'same_gender_open'      // no restriction
  | 'expired'               // 24h passed without first message

export function getFirstMoveStatus(
  match: Match,
  currentUserId: string,
  currentUserGender: string
): FirstMoveStatus {
  if (match.is_expired) return 'expired'

  if (match.first_move_gender === null) return 'same_gender_open'

  if (match.first_message_at !== null) return 'woman_messaged'

  return 'waiting_for_woman'
}

export function canSendMessage(
  match: Match,
  senderId: string,
  senderGender: string
): { allowed: boolean; reason?: string } {
  const status = getFirstMoveStatus(match, senderId, senderGender)

  if (status === 'expired') {
    return { allowed: false, reason: 'This match has expired' }
  }

  if (status === 'same_gender_open' || status === 'woman_messaged') {
    return { allowed: true }
  }

  // waiting_for_woman
  if (senderGender === 'woman') {
    return { allowed: true } // woman can send first
  } else {
    return {
      allowed: false,
      reason: 'Waiting for the other person to say hello first'
    }
  }
}
```

---

## Match Expiry Logic

```typescript
// supabase/functions/expire-matches/index.ts
// Runs every 15 minutes via Supabase cron

Deno.serve(async () => {
  // Find all expired hetero matches with no first message
  const { data: expiredMatches } = await supabase
    .from('matches')
    .select('id, user1_id, user2_id')
    .eq('is_active', true)
    .not('expires_at', 'is', null)
    .lt('expires_at', new Date().toISOString())
    .is('first_message_at', null)

  if (!expiredMatches?.length) {
    return new Response(JSON.stringify({ expired: 0 }))
  }

  const ids = expiredMatches.map(m => m.id)

  // Mark as expired
  await supabase
    .from('matches')
    .update({ is_active: false, is_expired: true })
    .in('id', ids)

  // Send expiry notifications
  for (const match of expiredMatches) {
    await sendExpiredNotification(match.user1_id)
    await sendExpiredNotification(match.user2_id)
  }

  return new Response(JSON.stringify({ expired: ids.length }))
})
```

### Cron schedule (Supabase)

```sql
-- In Supabase Dashboard → Edge Functions → Cron
SELECT cron.schedule(
  'expire-matches',
  '*/15 * * * *',  -- every 15 minutes
  $$
  SELECT net.http_post(
    url := 'https://YOUR_PROJECT.supabase.co/functions/v1/expire-matches',
    headers := '{"Authorization": "Bearer YOUR_ANON_KEY"}'::jsonb
  )
  $$
);
```

---

## Anti-Ghost Algorithm

Detects and demotes profiles that consistently ghost (match but never message).

```sql
-- ghost_score: 0.0 (good) to 1.0 (serial ghoster)
ghost_score = (
  SELECT
    COALESCE(
      (matches_ghosted::float / NULLIF(total_matches, 0)),
      0
    )
  FROM (
    SELECT
      COUNT(*) FILTER (WHERE is_expired = true AND first_message_at IS NULL
                       AND (user1_id = candidate.id OR user2_id = candidate.id))
        AS matches_ghosted,
      COUNT(*) FILTER (WHERE user1_id = candidate.id OR user2_id = candidate.id)
        AS total_matches
    FROM matches
  ) ghost_stats
)

-- Apply ghost penalty to final score
final_score = final_score * (1.0 - ghost_score * 0.5)
-- A 100% ghoster gets 50% score reduction
-- A 50% ghoster gets 25% score reduction
```

---

## Premium vs Free Discovery

```typescript
// packages/shared/constants/limits.ts
export const SWIPE_LIMITS = {
  free: {
    daily_swipes: 50,
    super_likes_per_day: 3,
    can_see_who_liked: false,
    can_rewind: false,
    advanced_filters: false,
    boost_credits_per_week: 0,
  },
  gold: {
    daily_swipes: Infinity,
    super_likes_per_day: 5,
    can_see_who_liked: true,
    can_rewind: true,
    advanced_filters: true,    // height, education, religion filter
    boost_credits_per_week: 1,
  },
} as const

// Enforce in edge function — not client side
export async function checkSwipeLimit(userId: string): Promise<boolean> {
  const { data: profile } = await supabase
    .from('profiles')
    .select('is_premium, daily_swipe_count, swipe_reset_at')
    .eq('id', userId)
    .single()

  if (profile.is_premium) return true // no limit

  // Reset count if new day
  const resetAt = new Date(profile.swipe_reset_at)
  const now = new Date()
  if (now.toDateString() !== resetAt.toDateString()) {
    await supabase
      .from('profiles')
      .update({ daily_swipe_count: 0, swipe_reset_at: now.toISOString() })
      .eq('id', userId)
    return true
  }

  return profile.daily_swipe_count < SWIPE_LIMITS.free.daily_swipes
}
```

---

## Caching Strategy

| Layer | What is cached | TTL | Invalidated when |
|---|---|---|---|
| Supabase `feed_cache` table | Discovery feed (20 profiles) | 5 min | Profile updated |
| Expo `AsyncStorage` | Last 5 preloaded cards | Session | On swipe |
| Supabase `feed_cache` | Liked-you list (premium) | 10 min | New like received |
| Next.js ISR (admin) | Dashboard KPIs | 60 sec | N/A |

```typescript
// apps/mobile/hooks/useDiscoveryFeed.ts
import { useInfiniteQuery } from '@tanstack/react-query'

export function useDiscoveryFeed(userId: string) {
  return useInfiniteQuery({
    queryKey: ['discovery', userId],
    queryFn: async ({ pageParam = 0 }) => {
      const { data } = await supabase.functions.invoke('discovery-feed', {
        body: { user_id: userId, page: pageParam }
      })
      return data.profiles
    },
    getNextPageParam: (_, pages) => pages.length,
    staleTime: 5 * 60 * 1000,   // 5 minutes
    gcTime: 10 * 60 * 1000,     // 10 minutes
  })
}
```

---

## Kerala-Specific Signals

These signals are unique to this app vs generic Bumble clone.

### 1. Religion + Community matching
- Religion: Hindu / Christian / Muslim / Other
- Community (Hindu): Nair, Ezhava, Namboothiri, Scheduled Caste, Other
- Community (Christian): Catholic, Syrian Christian, CSI, Marthoma, Other
- Community (Muslim): Sunni, Mujahid, Other
- Weight: only applied if user explicitly sets preference
- Default: no preference = 0.5 neutral score

### 2. Nakshatra (Star) compatibility
- 27 nakshatras mapped to Malayalam names
- Porutham score calculated using Dina Porutham method
- Only scored if both profiles have star set
- Weight: 10% of compatibility signal

### 3. Mother tongue preference
- Malayalam, Tamil, Kannada, Telugu, Hindi, English
- Strong signal for communication comfort
- Weight: 20% of compatibility signal

### 4. Location districts
- Kerala districts: Thiruvananthapuram, Kollam, Pathanamthitta,
  Alappuzha, Kottayam, Idukki, Ernakulam, Thrissur, Palakkad,
  Malappuram, Kozhikode, Wayanad, Kannur, Kasaragod
- District-level matching score added as soft signal (5%)
- Users from UAE/Gulf shown as "NRI" with 30km default radius override

### 5. Education + profession tier
```typescript
export const EDUCATION_TIERS: Record<string, number> = {
  'High school':   1,
  'Diploma':       2,
  'Bachelor':      3,
  'Master':        4,
  'MBA':           4,
  'Doctor (MBBS)': 5,
  'PhD':           5,
  'CA/CMA':        4,
}
// Education score = 1 - |tier_diff| / 4 (capped at 0)
```

---

## Performance Optimizations

### Required indexes

```sql
-- Location index (PostGIS GIST)
CREATE INDEX idx_profiles_location
  ON profiles USING GIST (location);

-- Activity index
CREATE INDEX idx_profiles_last_active
  ON profiles (last_active DESC);

-- Swipes lookup (prevent re-showing swiped profiles)
CREATE INDEX idx_swipes_swiper
  ON swipes (swiper_id, swiped_id);

-- Blocks lookup
CREATE INDEX idx_blocks_blocker
  ON blocks (blocker_id);

-- Boost active lookup
CREATE INDEX idx_boosts_active
  ON boosts (user_id, ends_at)
  WHERE ends_at > NOW();

-- pgvector HNSW index (fast approximate nearest neighbour)
CREATE INDEX idx_profiles_vector
  ON profiles USING hnsw (interests_vector vector_cosine_ops)
  WITH (m = 16, ef_construction = 64);

-- Profile interests
CREATE INDEX idx_profile_interests_profile
  ON profile_interests (profile_id);

CREATE INDEX idx_profile_interests_interest
  ON profile_interests (interest_id);
```

### Query performance targets

| Query | Target | Method |
|---|---|---|
| Discovery feed (20 profiles) | < 200ms | Indexes + caching |
| Mutual match check | < 50ms | Indexed lookup |
| Message send | < 100ms | Direct insert |
| Realtime delivery | < 300ms | Supabase Realtime |
| Photo load | < 500ms | Cloudflare CDN |

---

## Testing the Algorithm

### Seed test data

```typescript
// supabase/seed.ts
const TEST_PROFILES = [
  {
    name: 'Test Woman A',
    gender: 'woman',
    age: 26,
    location: 'POINT(76.2711 10.8505)', // Ernakulam
    religion: 'Hindu',
    community: 'Nair',
    star: 'Thiruvonam',
    interests: [1, 3, 7, 11],
    last_active: new Date().toISOString(),
  },
  {
    name: 'Test Man B',
    gender: 'man',
    age: 28,
    location: 'POINT(76.3388 10.8956)', // 8km from A
    religion: 'Hindu',
    community: 'Nair',
    star: 'Chithira',
    interests: [1, 4, 7, 14],
    last_active: new Date().toISOString(),
  },
]
```

### Score breakdown logging

```typescript
// Enable in development only
export function logScoreBreakdown(
  candidateId: string,
  scores: ScoreBreakdown
) {
  if (__DEV__) {
    console.table({
      candidate: candidateId,
      distance:      scores.distance_score.toFixed(3),
      activity:      scores.activity_score.toFixed(3),
      interests:     scores.interest_overlap.toFixed(3),
      compatibility: scores.compatibility_score.toFixed(3),
      ai_similarity: scores.ai_similarity.toFixed(3),
      boost:         scores.boost_multiplier.toFixed(3),
      quality:       scores.quality_penalty.toFixed(3),
      FINAL:         scores.final_score.toFixed(3),
    })
  }
}
```

### Unit tests (Vitest)

```typescript
// packages/shared/__tests__/matchingAlgorithm.test.ts
import { describe, it, expect } from 'vitest'
import { distanceScore, activityScore, getNakshatraScore } from '../utils'

describe('distanceScore', () => {
  it('returns 1.0 for < 5km', () => expect(distanceScore(3)).toBe(1.0))
  it('returns 0.55 for 40km',  () => expect(distanceScore(40)).toBe(0.55))
  it('returns 0.02 for 500km', () => expect(distanceScore(500)).toBe(0.02))
})

describe('activityScore', () => {
  it('returns 1.0 for active 30min ago', () => {
    const recent = new Date(Date.now() - 30 * 60 * 1000).toISOString()
    expect(activityScore(recent)).toBe(1.0)
  })
})

describe('getNakshatraScore', () => {
  it('returns a value between 0 and 1', () => {
    const score = getNakshatraScore('Thiruvonam', 'Chithira')
    expect(score).toBeGreaterThanOrEqual(0)
    expect(score).toBeLessThanOrEqual(1)
  })
})
```

---

## Future Improvements

- [ ] **Collaborative filtering** — "users like you also liked..."
- [ ] **Conversation quality score** — promote profiles that lead to real conversations
- [ ] **Photo attractiveness score** — optional ML model on profile photos
- [ ] **Response rate signal** — demote profiles that never reply to messages
- [ ] **Time-of-day personalisation** — surface night owls to night owls
- [ ] **Seasonal signals** — Onam, Vishu, Christmas boosts in Kerala
- [ ] **Feedback loop** — use swipe data to retrain signal weights monthly
- [ ] **A/B test weight variations** — measure match-to-message conversion rate
