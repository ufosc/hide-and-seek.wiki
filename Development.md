# Hide and Seek Development Wiki

This document provides an in-depth guide to the Hide and Seek codebase, explaining core technologies and how to implement new features.

## Getting Started

Check the README.md for now!

## Core Technologies

The Hide and Seek project uses several modern technologies to create a robust application:

- **[React Native](https://reactnative.dev/)** - Mobile application framework for cross-platform development
- **[Expo](https://expo.dev/)** - Framework and platform for universal React applications
- **[Supabase](https://supabase.com/)** - Open source Firebase alternative with authentication and PostgreSQL database
- **[tRPC](https://trpc.io/)** - End-to-end typesafe APIs made simple
- **[Drizzle ORM](https://orm.drizzle.team/)** - TypeScript ORM for SQL databases with a focus on type safety
- **[Zod](https://zod.dev/)** - TypeScript-first schema validation with static type inference
- **[Next.js](https://nextjs.org/)** - React framework for server-rendered applications (used for docs)
- **[Turborepo](https://turbo.build/repo)** - High-performance build system for JavaScript and TypeScript monorepos
- **[Nativewind](https://www.nativewind.dev/overview/)** - Styling system that allows for tailwind inline styles
- **[React Native Reusables](https://rnr-docs.vercel.app/getting-started/introduction/)** - Premade customizable components that use Nativewind

## Creating a New Feature

This guide walks you through the process of adding a new feature to the Hide and Seek application, from database schema to UI integration.

### 1. Define Input and Output Types with Zod

First, create schemas that define the shape of your data using Zod. This ensures type safety throughout your application.

```typescript
// In packages/shared-types/yourFeature.api.ts
import { z } from 'zod';

// Input validation schema
export const createYourFeatureSchema = z.object({
  name: z.string().min(1, "Name is required"),
  description: z.string().optional(),
  someNumber: z.number().positive(),
});

// Output type schema
export const yourFeatureResponseSchema = z.object({
  id: z.number(),
  name: z.string(),
  description: z.string().nullable(),
  someNumber: z.number(),
  createdAt: z.date(),
});

// Type exports for use in your application
export type CreateYourFeatureInput = z.infer<typeof createYourFeatureSchema>;
export type YourFeatureResponse = z.infer<typeof yourFeatureResponseSchema>;
```

### 2. Create Drizzle Table Definition

Next, define your database table structure using Drizzle ORM by adding to the existing schema file.

```typescript
// In packages/schema/src/schema.ts
import { pgTable, serial, text, timestamp, integer } from "drizzle-orm/pg-core";

// ...existing code...

// Drizzle table definition for your feature
export const yourFeatures = pgTable("your_features", {
  id: serial("id").primaryKey(),
  name: text("name").notNull(),
  description: text("description"),
  someNumber: integer("some_number").notNull(),
  createdAt: timestamp("created_at").defaultNow(),
});
```

### 3. Push Schema Changes to Database

After defining your table, push these changes to your Supabase database from the project root:

```bash
# Generate migration (optional but recommended for production)
yarn run db:migrate

# Push changes to database
yarn run db:push
```

### 4. Define a tRPC Router

Create a new tRPC router for your feature to handle API requests:

```typescript
// In packages/trpc/src/routers/yourFeature.ts
import { publicProcedure, router } from '../trpc';
import { createYourFeatureSchema } from '@repo/shared-types/yourFeature.api';
import { z } from 'zod';
import { eq } from 'drizzle-orm';

import { yourFeatures } from '@repo/schema/src/schema';

export const yourFeatureRouter = router({
  create: publicProcedure
    .input(createYourFeatureSchema)
    .mutation(async ({ ctx, input }) => {
      const result = await ctx.db.insert(yourFeatures).values({
        name: input.name,
        description: input.description || null,
        someNumber: input.someNumber,
      }).returning();
      
      return result[0];
    }),
    
  getById: publicProcedure
    .input(z.object({ id: z.number() }))
    .query(async ({ ctx, input }) => {
      const result = await ctx.db
        .select()
        .from(yourFeatures)
        .where(eq(yourFeatures.id, input.id));
        
      if (result.length === 0) {
        throw new Error("Feature not found");
      }
      
      return result[0];
    }),
    
  getAll: publicProcedure
    .query(async ({ ctx }) => {
      return await ctx.db.select().from(yourFeatures);
    }),
});
```

### 5. Add Your Router to the Main Router:
bject

Add your new router to the main application router:

```typescript
// In packages/trpc/src/root.ts
export const appRouter = router({
  // ... other routes
  yourFeature: yourFeatureRouter,
  // export your router here and set the name of the router as the key
});

// ...existing code...
```

### 6. Create a Page in the Router (for Expo Router)

Create a page for your feature in the Expo app:

```typescript
// In apps/mobile/app/(tabs)/your-feature.tsx

import { api } from "@/lib/trpc";
import { CreateYourFeatureInput } from "@repo/shared-types/yourFeature.api";

export default function YourFeaturePage() {
  const [name, setName] = useState('');
  const [description, setDescription] = useState('');
  const [someNumber, setSomeNumber] = useState('0');
  
  const utils = api.useUtils();
  
  // Query to get all items
  const { data: items, isLoading } = api.yourFeature.getAll.useQuery();
  
  // Mutation to create a new item
  const createMutation = api.yourFeature.create.useMutation({
    onSuccess: (data) => {
      Alert.alert(
        "Feature Created",
        `Successfully created item with id: ${data.id}`
      );
      // Reset form fields
      setName('');
      setDescription('');
      setSomeNumber('0');
      
      // Invalidate query cache to refetch the list
      utils.yourFeature.getAll.invalidate();
    },
    onError: (error) => {
      Alert.alert("Error", error.message);
      console.error(error);
    }
  });
  
  const handleSubmit = () => {
    const input: CreateYourFeatureInput = {
      name,
      description: description || undefined,
      someNumber: parseInt(someNumber)
    };

    createMutation.mutate(input);
  };
  
  return (
    <SafeAreaView>
      <Text>Your Feature</Text>
      
      <View>
        <Text>Add New Item</Text>
        
        <TextInput
          placeholder="Name"
          value={name}
          onChangeText={setName}
        />
        
        <TextInput
          placeholder="Description (optional)"
          value={description}
          onChangeText={setDescription}
        />
        
        <TextInput
          placeholder="Number"
          value={someNumber}
          onChangeText={setSomeNumber}
          keyboardType="numeric"
        />
        
        <Button 
          title={createMutation.isPending ? "Creating..." : "Create Item"}
          onPress={handleSubmit}
          disabled={createMutation.isPending}
        />
      </View>
      
      <Text>Items List</Text>
      
      {isLoading ? (
        <Text>Loading...</Text>
      ) : (
        <FlatList
          data={items}
          keyExtractor={(item) => item.id.toString()}
          renderItem={({ item }) => (
            <View>
              <Text>{item.name}</Text>
              {item.description && <Text>{item.description}</Text>}
              <Text>Number: {item.someNumber}</Text>
            </View>
          )}
        />
      )}
    </SafeAreaView>
  );
}

```

### 7. Add the Page to the Tab Navigation

Add your feature to the tab navigation in the Expo app:

```typescript
// In apps/mobile/app/(tabs)/_layout.tsx
import React from 'react';
import { Tabs } from 'expo-router';
import { FontAwesome } from '@expo/vector-icons';

export default function TabLayout() {
  return (
    <Tabs>
      {/* ... existing tabs */}
      
      <Tabs.Screen
        name="your-feature"
        options={{
          title: 'Your Feature',
          tabBarIcon: ({ color }) => (
            <FontAwesome name="star" size={24} color={color} />
          ),
        }}
      />
    </Tabs>
  );
}
```

### 8. Testing with Postman

To test your tRPC endpoints using Postman:

1. **Local testing**:
   - URL: `http://127.0.0.1:54321/functions/v1/trpc/yourFeature.getAll`
   - Method: GET
   - Headers:
     - Add `Authorization: Bearer EXPO_PUBLIC_SUPABASE_API_KEY` (use your actual API key)
     - Add `Content-Type: application/json`

2. **Testing with ngrok forwarding**:
   - URL: `http://YOUR_NGROK_URL/functions/v1/trpc/yourFeature.getAll`
   - Same headers as above

3. **For POST requests** (e.g., creating a new item):
   - URL: `http://127.0.0.1:54321/functions/v1/trpc/yourFeature.create`
   - Method: POST
   - Headers: Same as above
   - Body (raw JSON):
     ```json
     {
       "name": "Test Feature",
       "description": "Testing the API",
       "someNumber": 42
     }
     ```

4. **Response format**:
   - Successful responses will return a JSON object with your data
   - Error responses will include error details to help with debugging

5. **Verifying the data**:
   - After creating items, try the getAll endpoint to confirm your data was saved
   - You can also check the Supabase table editor to see the actual records

It's important to use the correct endpoint URL with the `/trpc/` path segment followed by your router name and procedure name. The Authorization header is crucial for authentication.

## Best Practices

1. **Type Safety**: Always define Zod schemas for input validation and type inference
2. **Error Handling**: Implement proper error handling in both client and server code
3. **Code Organization**: Keep related functionality together in the same files or folders
4. **Testing**: Write tests for critical functionality to ensure reliability
5. **Documentation**: Document your code and APIs to help other developers understand your work
