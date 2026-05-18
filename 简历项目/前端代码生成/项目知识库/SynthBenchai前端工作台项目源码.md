# 项目源码

## 首页

### src/app/layout.tsx

```tsx
import { ClerkProvider } from "@clerk/nextjs";
import type { Metadata } from "next";
import { Geist, Geist_Mono } from "next/font/google";

import { ReactQueryProvider } from "@/components/providers/react-query-provider";
import { Toaster } from "sonner";
import { ThemeProvider } from "next-themes";
import { APP_DESCRIPTION, APP_NAME } from "@/lib/branding";

// 根布局中统一引入全局样式，确保整个 App Router 都能复用基础样式。
import "./globals.css";

// 将 Google Fonts 注册为 CSS 变量，便于在全局样式中统一引用。
const geistSans = Geist({
  variable: "--font-geist-sans",
  subsets: ["latin"],
});

const geistMono = Geist_Mono({
  variable: "--font-geist-mono",
  subsets: ["latin"],
});

// 定义应用默认的页面标题与描述，供 Next.js 自动注入元信息。
export const metadata: Metadata = {
  title: APP_NAME,
  description: APP_DESCRIPTION,
};

/**
 * 应用根布局。
 * 负责在最外层注入认证、主题、数据查询与全局消息提示等通用能力。
 */
export default async function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <ClerkProvider>
      <html lang="zh-CN" suppressHydrationWarning>
        <body
          className={`${geistSans.variable} ${geistMono.variable} antialiased`}
        >
          {/* 根级 Provider 统一管理查询缓存、主题切换和全局提示。 */}
          <ReactQueryProvider>
            <ThemeProvider
              attribute="class"
              defaultTheme="system"
              enableSystem
              disableTransitionOnChange
            >
              <Toaster />
              {children}
            </ThemeProvider>
          </ReactQueryProvider>
        </body>
      </html>
    </ClerkProvider>
  );
}

```

### src/app/(home)/layout.tsx

```tsx
import { Navbar } from "@/modules/home/ui/components/navbar";

/**
 * 首页分组布局。
 * 负责为首页相关页面注入统一的导航、背景氛围和内容容器。
 */
export default function HomeLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <main className="flex min-h-screen flex-col">
      {/* 顶部导航在首页分组下保持一致。 */}
      <Navbar />
      {/* 背景渐变层仅负责视觉氛围，不参与页面内容布局。 */}
      <div className="absolute inset-0 -z-10 h-full w-full bg-background [background-image:radial-gradient(circle_at_top,_rgba(59,130,246,0.14),_transparent_30%),radial-gradient(circle_at_80%_18%,_rgba(168,85,247,0.10),_transparent_22%)]" />
      {/* 内容容器负责承载具体页面内容并提供统一留白。 */}
      <div className="flex flex-1 flex-col px-4 pb-8">{children}</div>
    </main>
  );
}

```

### src/app/(home)/page.tsx

```tsx
"use client";

import { BlocksIcon, GitCompareArrowsIcon, SearchCodeIcon } from "lucide-react";
import { motion } from "framer-motion";
import { appText } from "@/lib/app-text";
import { ProjectForm } from "@/modules/home/ui/components/project-form";
import { ProjectsList } from "@/modules/home/ui/components/projects-list";

// 首页亮点标签对应的图标，按文案顺序与配置项一一对应。
const HIGHLIGHT_ICONS = [BlocksIcon, GitCompareArrowsIcon, SearchCodeIcon];

/**
 * 首页主页面。
 * 负责展示品牌主视觉、项目创建入口以及最近项目列表。
 */
export default function Home() {
  const text = appText.home;

  return (
    <div className="mx-auto flex w-full max-w-5xl flex-col pb-10 pt-28">
      <section className="flex flex-1 flex-col items-center justify-center">
        <motion.div
          className="w-full space-y-8"
          initial={{ opacity: 0, y: 16 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.45 }}
        >
          {/* 顶部徽标用于快速传达首页主题。 */}
          <div className="flex justify-center">
            <div className="inline-flex items-center gap-2 rounded-full border bg-background/80 px-4 py-2 text-sm text-muted-foreground shadow-sm backdrop-blur">
              <BlocksIcon className="size-4 text-primary" />
              {text.hero.badge}
            </div>
          </div>

          {/* 主标题和说明文案集中承载首页核心信息。 */}
          <div className="space-y-4 text-center">
            <h1 className="mx-auto max-w-4xl text-balance text-4xl font-semibold tracking-tight md:text-6xl">
              {text.hero.title}
            </h1>
            <p className="mx-auto max-w-2xl text-base leading-7 text-muted-foreground md:text-lg">
              {text.hero.description}
            </p>
          </div>

          {/* 三个亮点标签通过统一映射生成，便于保持结构和文案同步。 */}
          <div className="flex flex-wrap justify-center gap-3">
            {text.hero.highlights.map((highlight, index) => {
              const Icon = HIGHLIGHT_ICONS[index];

              return (
                <div
                  key={highlight.label}
                  className="inline-flex items-center gap-2 rounded-full border bg-background/80 px-4 py-2 text-sm text-muted-foreground shadow-sm backdrop-blur"
                >
                  <Icon className="size-4 text-primary" />
                  <span>{highlight.label}</span>
                </div>
              );
            })}
          </div>

          {/* 项目创建区提供首页最主要的操作入口。 */}
          <div className="mx-auto w-full max-w-3xl space-y-4">
            <div className="px-1">
              <div className="space-y-1">
                <p className="text-sm font-medium">{text.composer.eyebrow}</p>
                <p className="text-sm text-muted-foreground">
                  {text.composer.description}
                </p>
              </div>
            </div>

            <ProjectForm />
          </div>
        </motion.div>
      </section>

      {/* 页面底部展示用户已有项目，方便继续编辑或查看。 */}
      <ProjectsList />
    </div>
  );
}

```

## 项目页

### src/app/projects/[projectId]/page.tsx

```tsx
import { auth } from "@clerk/nextjs/server";
import { messagesKeys } from "@/modules/messages/lib/api";
import { getMessages } from "@/modules/messages/server/service";
import { projectsKeys } from "@/modules/projects/lib/api";
import { getProjectById } from "@/modules/projects/server/service";
import { ProjectView } from "@/modules/projects/ui/views/project-views";
import { ProjectRouteFallback } from "@/modules/projects/ui/components/project-route-fallback";
import { makeQueryClient } from "@/lib/query-client";
import { dehydrate, HydrationBoundary } from "@tanstack/react-query";

interface Props {
  params: Promise<{
    projectId: string;
  }>;
}

/**
 * 项目工作台的服务端入口。
 * 上游由 Next.js 动态路由提供 `projectId`，并通过 Clerk 会话拿到当前用户；
 * 下游会把项目详情和消息列表预取到 React Query 缓存中，供 `ProjectView` 直接水合，
 * 避免客户端首屏再次发起同样的请求。
 */
const Page = async ({ params }: Props) => {
  const { projectId } = await params;
  const { userId } = await auth();

  if (!userId) {
    return <ProjectRouteFallback mode="error" />;
  }

  const queryClient = makeQueryClient();

  try {
    // 首屏同时预取项目元数据和消息列表，并复用 service 层做项目归属校验。
    const [messages, project] = await Promise.all([
      getMessages({
        projectId,
        userId,
      }),
      getProjectById({
        id: projectId,
        userId,
      }),
    ]);

    // 直接按客户端使用的 key 回填缓存，这样首屏数据可以被 `ProjectView` 直接复用。
    queryClient.setQueryData(messagesKeys.list(projectId), messages);
    queryClient.setQueryData(projectsKeys.detail(projectId), project);
  } catch {
    return <ProjectRouteFallback mode="error" />;
  }

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <ProjectView projectId={projectId} />
    </HydrationBoundary>
  );
};

export default Page;

```

### src/lib/query-client.ts

```tsx
import { QueryClient } from "@tanstack/react-query";
import superjson from "superjson";

/**
 * 创建一份同时兼容服务端水合和客户端反序列化的 React Query Client。
 * 项目里所有 server/client query client 都基于这套默认配置生成。
 */
export function makeQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        // 工作台状态变化频繁，但短时间内重复进入同一路由时仍可复用短暂的新鲜数据。
        staleTime: 30 * 1000,
      },
      dehydrate: {
        serializeData: superjson.serialize,
      },
      hydrate: {
        deserializeData: superjson.deserialize,
      },
    },
  });
}

```

### src/modules/messages/lib/api.ts

```tsx
import type { Message } from "@/generated/prisma";
import { queryOptions } from "@tanstack/react-query";
import { apiFetch } from "@/lib/api-client";
import type { CreateMessageInput, GetMessagesInput } from "@/modules/messages/lib/schemas";
import type { MessageWithRelations } from "@/modules/messages/lib/types";

// 消息列表的 query key 以项目为作用域，必须与服务端预取/失效时使用的 key 保持一致。
export const messagesKeys = {
  all: ["messages"] as const,
  list: (projectId: string) => [...messagesKeys.all, "list", projectId] as const,
};

/**
 * 获取项目消息列表的 React Query 配置。
 * 返回结构是工作台需要的带关系消息，而不是数据库原始 `Message`。
 */
export function getMessagesQueryOptions(input: GetMessagesInput) {
  return queryOptions({
    queryKey: messagesKeys.list(input.projectId),
    queryFn: () =>
      apiFetch<MessageWithRelations[]>(
        `/api/projects/${input.projectId}/messages`
      ),
  });
}

/**
 * 向项目消息接口提交一条新的用户 prompt。
 * 接口返回的是刚创建的用户消息；assistant 占位消息和后续任务状态需通过列表查询获取。
 */
export function createMessageRequest(input: CreateMessageInput) {
  return apiFetch<Message>(`/api/projects/${input.projectId}/messages`, {
    method: "POST",
    body: JSON.stringify({
      value: input.value,
    }),
  });
}

```

### src/modules/projects/lib/api.ts

```tsx
import type { Project } from "@/generated/prisma";
import { queryOptions } from "@tanstack/react-query";
import { apiFetch } from "@/lib/api-client";
import type {
  CreateProjectInput,
  GetProjectInput,
} from "@/modules/projects/lib/schemas";

// 项目列表与详情分离 query key，便于列表刷新时不误伤当前工作台详情缓存。
export const projectsKeys = {
  all: ["projects"] as const,
  list: () => [...projectsKeys.all, "list"] as const,
  detail: (projectId: string) =>
    [...projectsKeys.all, "detail", projectId] as const,
};

/**
 * 获取当前用户项目列表的 React Query 配置。
 */
export function getProjectsQueryOptions() {
  return queryOptions({
    queryKey: projectsKeys.list(),
    queryFn: () => apiFetch<Project[]>("/api/projects"),
  });
}

/**
 * 获取单个项目详情的 React Query 配置。
 * 该 key 会被项目页服务端入口预取并水合到客户端。
 */
export function getProjectQueryOptions(input: GetProjectInput) {
  return queryOptions({
    queryKey: projectsKeys.detail(input.id),
    queryFn: () => apiFetch<Project>(`/api/projects/${input.id}`),
  });
}

/**
 * 创建新项目并触发首轮生成任务。
 */
export function createProjectRequest(input: CreateProjectInput) {
  return apiFetch<Project>("/api/projects", {
    method: "POST",
    body: JSON.stringify(input),
  });
}

```

### src/modules/messages/server/service.ts

```tsx
import "server-only";

import type { Message } from "@/generated/prisma";
import { AppError } from "@/lib/app-error";
import prisma from "@/lib/db";
import {
  isPrismaTransactionStartTimeoutError,
  rethrowAsDatabaseError,
} from "@/lib/database-error";
import { inngest } from "@/inngest/client";
import {
  collectProjectSnapshotFromSandbox,
  isFragmentSnapshotLikelyIncomplete,
} from "@/inngest/project-snapshot";
import {
  createMessageInputSchema,
  getMessagesInputSchema,
  type CreateMessageInput,
  type GetMessagesInput,
} from "@/modules/messages/lib/schemas";
import type { MessageWithRelations } from "@/modules/messages/lib/types";
import {
  buildQueuedTaskRunOperations,
  markTaskRunDispatchFailed,
  runPrismaOperationsSequentially,
  timeoutStaleTaskRuns,
} from "@/modules/projects/server/task-run-helpers";

/**
 * 仅用于确认项目存在且归属于当前用户。
 * `createMessage` 在真正入队任务前先走这层校验，避免给无权访问的项目写入消息和任务记录。
 */
async function assertProjectExists(input: { projectId: string; userId: string }) {
  const project = await prisma.project.findFirst({
    where: {
      id: input.projectId,
      userId: input.userId,
    },
  });

  if (!project) {
    throw new AppError({
      code: "NOT_FOUND",
      message: "Project not found",
    });
  }

  return project;
}

/**
 * 读取某个项目的消息时间线。
 * 上游通常是项目页首屏预取和 `/api/projects/[projectId]/messages`；
 * 权限约束通过 `message.project.userId` 限定，只返回当前用户自己的项目消息。
 * 返回结果会额外带上 Workbench 所需的 `fragment` 与 `assistantTaskRun.requestMessage`，
 * 并在必要时补齐 fragment 文件快照。
 *
 * 成功返回时的数据格式示意：
 * ```ts
 * [
 *   {
 *     id: string;
 *     content: string;
 *     role: "USER" | "ASSISTANT";
 *     type: "RESULT" | "ERROR";
 *     createdAt: Date;
 *     updatedAt: Date;
 *     projectId: string;
 *     fragment: {
 *       id: string;
 *       messageId: string;
 *       sandboxUrl: string;
 *       sandboxId: string | null;
 *       title: string;
 *       files: Prisma.JsonValue; // 通常是 { [filePath]: fileContent }
 *       basedOnFragmentId: string | null;
 *       taskRunId: string | null;
 *       createdAt: Date;
 *       updatedAt: Date;
 *     } | null;
 *     assistantTaskRun: {
 *       id: string;
 *       projectId: string;
 *       requestMessageId: string;
 *       assistantMessageId: string;
 *       basedOnFragmentId: string | null;
 *       stage:
 *         | "QUEUED"
 *         | "SANDBOX"
 *         | "GENERATING"
 *         | "RETRYING"
 *         | "FINALIZING"
 *         | "COMPLETED"
 *         | "FAILED"
 *         | "TIMEOUT";
 *       status: "PENDING" | "RUNNING" | "SUCCEEDED" | "FAILED";
 *       attempt: number;
 *       sandboxId: string | null;
 *       startedAt: Date;
 *       finishedAt: Date | null;
 *       errorCode: string | null;
 *       errorMessage: string | null;
 *       createdAt: Date;
 *       updatedAt: Date;
 *       requestMessage: {
 *         id: string;
 *         content: string;
 *       };
 *     } | null;
 *   }
 * ]
 * ```
 */
export async function getMessages(input: GetMessagesInput & { userId: string }) {
  const parsedInput = getMessagesInputSchema.parse(input);

  try {
    // 先把长时间没有心跳的任务标记为超时，避免前端一直把旧任务当成进行中状态轮询。
    await timeoutStaleTaskRuns(prisma, {
      projectId: parsedInput.projectId,
    });

    // 这里一次性带出版本面板和消息线程需要的关系数据：
    // - `fragment` 用于版本列表、预览链接和文件树
    // - `assistantTaskRun.requestMessage` 用于把 assistant 回复重新关联到触发它的用户提示词
    const messages = await prisma.message.findMany({
      where: {
        projectId: parsedInput.projectId,
        project: {
          userId: input.userId,
        },
      },
      include: {
        fragment: true,
        assistantTaskRun: {
          include: {
            requestMessage: {
              select: {
                id: true,
                content: true,
              },
            },
          },
        },
      },
      orderBy: {
        createdAt: "asc",
      },
    });

    // fragment.files 存的是 Prisma JSON，这里只保留可靠的字符串文件内容，
    // 便于判断当前快照是否疑似残缺，并避免异常结构污染后续 Workbench 文件视图。
    for (const message of messages) {
      const fragment = message.fragment;

      if (!fragment?.sandboxId) {
        continue;
      }

      const currentFiles =
        fragment.files && typeof fragment.files === "object" && !Array.isArray(fragment.files)
          ? Object.fromEntries(
              Object.entries(fragment.files).filter(
                (entry): entry is [string, string] => typeof entry[1] === "string"
              )
            )
          : {};

      if (!isFragmentSnapshotLikelyIncomplete(currentFiles)) {
        continue;
      }

      try {
        // 某些历史 fragment 只保留了部分文件快照，读取时再回源 sandbox 尝试补齐。
        // 这里是尽力而为的修复流程，失败只记录告警，不阻断消息列表返回。
        const snapshotFiles = await collectProjectSnapshotFromSandbox(
          fragment.sandboxId,
          currentFiles
        );

        await prisma.fragment.update({
          where: {
            id: fragment.id,
          },
          data: {
            files: snapshotFiles,
          },
        });

        fragment.files = snapshotFiles;
      } catch (error) {
        console.warn("Failed to hydrate fragment snapshot from sandbox", {
          fragmentId: fragment.id,
          sandboxId: fragment.sandboxId,
          error,
        });
      }
    }

    return messages as MessageWithRelations[];
  } catch (error) {
    rethrowAsDatabaseError(error);
  }
}

/**
 * 为现有项目创建一条新的用户消息，并把对应的代码生成任务排入队列。
 * 上游通常是项目工作台里的发送/重试操作；
 * 返回值只包含刚创建的用户消息，assistant 占位消息、taskRun 状态和后续产物
 * 会由轮询 `getMessages` 的客户端继续消费。
 */
export async function createMessage(input: CreateMessageInput & { userId: string }) {
  const parsedInput = createMessageInputSchema.parse(input);

  try {
    await assertProjectExists({
      projectId: parsedInput.projectId,
      userId: input.userId,
    });

    // 新任务默认基于当前项目最近一次产出的 fragment 继续生成，
    // 这样下游 agent 可以在已有版本上下文上增量修改，而不是每次都从空白状态开始。
    const latestFragment = await prisma.fragment.findFirst({
      where: {
        message: {
          projectId: parsedInput.projectId,
        },
      },
      orderBy: {
        createdAt: "desc",
      },
      select: {
        id: true,
      },
    });

    // 一次提交会预先落库三类记录：
    // 1. 用户请求消息
    // 2. assistant 的排队占位消息
    // 3. 供异步 agent 消费和回写状态的 taskRun
    // `assistantMessageId` 会继续作为 Inngest 任务回写 UI 的锚点。
    const {
      requestMessageId,
      assistantMessageId,
      operations,
    } = buildQueuedTaskRunOperations(prisma, {
      projectId: parsedInput.projectId,
      prompt: parsedInput.value,
      basedOnFragmentId: latestFragment?.id ?? null,
    });

    try {
      await prisma.$transaction(operations);
    } catch (error) {
      if (!isPrismaTransactionStartTimeoutError(error)) {
        throw error;
      }

      // 数据库偶发拿不到事务启动窗口时，退化成顺序执行，尽量保证消息提交能力可用。
      await runPrismaOperationsSequentially(operations);
    }

    const createdMessage = await prisma.message.findUniqueOrThrow({
      where: {
        id: requestMessageId,
      },
    });

    try {
      // 真正的代码生成在异步工作流里执行；这里仅负责把任务投递出去。
      await inngest.send({
        name: "code-agent/run",
        data: {
          value: parsedInput.value,
          projectId: parsedInput.projectId,
          assistantMessageId,
        },
      });
    } catch (error) {
      console.error("Failed to dispatch code-agent/run event", error);

      // 如果事件没有成功投递，需要把占位消息和 taskRun 一并改成失败态，
      // 否则前端会一直看到“排队中/运行中”的假状态。
      await markTaskRunDispatchFailed(prisma, {
        assistantMessageId,
      });
    }

    return createdMessage as Message;
  } catch (error) {
    rethrowAsDatabaseError(error);
  }
}

```

### src/modules/projects/server/service.ts

```tsx
import "server-only";

import { randomUUID } from "node:crypto";
import type { Project } from "@/generated/prisma";
import { AppError } from "@/lib/app-error";
import prisma from "@/lib/db";
import {
  isPrismaTransactionStartTimeoutError,
  rethrowAsDatabaseError,
} from "@/lib/database-error";
import { inngest } from "@/inngest/client";
import {
  createProjectInputSchema,
  getProjectInputSchema,
  type CreateProjectInput,
  type GetProjectInput,
} from "@/modules/projects/lib/schemas";
import {
  buildQueuedTaskRunOperations,
  markTaskRunDispatchFailed,
  runPrismaOperationsSequentially,
} from "@/modules/projects/server/task-run-helpers";
import { generateSlug } from "random-word-slugs";

/**
 * `findFirst + userId` 会把“项目不存在”和“无权访问该项目”统一收口成 `NOT_FOUND`，
 * 避免把资源存在性泄露给非项目拥有者。
 */
function assertProjectOwner(project: Project | null) {
  if (!project) {
    throw new AppError({
      code: "NOT_FOUND",
      message: "Project not found",
    });
  }

  return project;
}

/**
 * 读取单个项目详情。
 * 上游通常是项目页首屏预取与 `/api/projects/[projectId]`；
 * 权限约束通过 `userId` 直接落在查询条件里。
 *
 * 成功返回时的数据格式示意：
 * ```ts
 * {
 *   id: string;
 *   name: string;
 *   userId: string;
 *   createdAt: Date;
 *   updatedAt: Date;
 *   lastActivityAt: Date;
 * }
 * ```
 */
export async function getProjectById(input: GetProjectInput & { userId: string }) {
  const parsedInput = getProjectInputSchema.parse(input);

  try {
    const project = await prisma.project.findFirst({
      where: {
        id: parsedInput.id,
        userId: input.userId,
      },
    });

    return assertProjectOwner(project);
  } catch (error) {
    rethrowAsDatabaseError(error);
  }
}

/**
 * 获取当前用户的项目列表，并按最近活动时间倒序返回。
 * 首页、项目切换器等入口依赖这里的排序来突出最近一次有生成或对话发生的项目。
 */
export async function getProjects(input: { userId: string }) {
  try {
    return await prisma.project.findMany({
      where: {
        userId: input.userId,
      },
      orderBy: {
        lastActivityAt: "desc",
      },
    });
  } catch (error) {
    rethrowAsDatabaseError(error);
  }
}

/**
 * 创建一个新项目，并为首条 prompt 立即排入代码生成任务。
 * 返回值是项目本身；后续消息、taskRun 和 fragment 产物会通过异步工作流持续补全。
 */
export async function createProject(input: CreateProjectInput & { userId: string }) {
  const parsedInput = createProjectInputSchema.parse(input);

  try {
    const projectId = randomUUID();
    const projectName = generateSlug(2, {
      format: "kebab",
    });

    // 新项目创建后首屏就需要看到一条用户消息和一条排队中的 assistant 占位消息，
    // 因此先复用通用的 taskRun 入队计划，再把 project.create 拼进同一批写操作里。
    const queuedTaskRunPlan = buildQueuedTaskRunOperations(prisma, {
      projectId,
      prompt: parsedInput.value,
      // 项目此时尚未创建，lastActivityAt 直接由 project.create 写入即可。
      skipProjectLastActivityUpdate: true,
    });

    const createProjectOperation = prisma.project.create({
      data: {
        id: projectId,
        userId: input.userId,
        name: projectName,
        lastActivityAt: queuedTaskRunPlan.now,
      },
    });

    // 顺序上必须先创建项目，再创建依赖该项目的 message/taskRun 记录。
    const operations = [createProjectOperation, ...queuedTaskRunPlan.operations];

    try {
      await prisma.$transaction(operations);
    } catch (error) {
      if (!isPrismaTransactionStartTimeoutError(error)) {
        throw error;
      }

      // 与消息创建流程保持一致：事务窗口不足时退化成顺序执行，尽量不影响新建项目。
      await runPrismaOperationsSequentially(operations);
    }

    const createdProject = await prisma.project.findUniqueOrThrow({
      where: {
        id: projectId,
      },
    });

    try {
      // 这里只负责投递异步生成任务；真正的代码生成和 fragment 写回都在 worker 中完成。
      await inngest.send({
        name: "code-agent/run",
        data: {
          value: parsedInput.value,
          projectId: createdProject.id,
          assistantMessageId: queuedTaskRunPlan.assistantMessageId,
        },
      });
    } catch (error) {
      console.error("Failed to dispatch code-agent/run event", error);

      // 如果派发失败，需要立即把 assistant 占位消息改成失败态，否则新项目会停在“排队中”。
      await markTaskRunDispatchFailed(prisma, {
        assistantMessageId: queuedTaskRunPlan.assistantMessageId,
      });
    }

    return createdProject;
  } catch (error) {
    rethrowAsDatabaseError(error);
  }
}

```

### src/modules/projects/ui/views/project-views.tsx

```tsx
"use client";

import {
  useMutation,
  useQueryClient,
  useQuery,
} from "@tanstack/react-query";
import { toast } from "sonner";
import { UserControl } from "@/components/user-control";
import { ApiClientError } from "@/lib/api-client";
import { appText, formatText } from "@/lib/app-text";
import {
  createMessageRequest,
  getMessagesQueryOptions,
  messagesKeys,
} from "@/modules/messages/lib/api";
import { getProjectQueryOptions } from "@/modules/projects/lib/api";
import { ProjectRouteFallback } from "../components/project-route-fallback";
import { WorkbenchShell } from "../workbench/workbench-shell";
import {
  deriveWorkbenchMessages,
  deriveWorkbenchVersions,
} from "../workbench/utils";

interface ProjectViewProps {
  projectId: string;
}

/**
 * 项目工作台的客户端容器。
 * 上游依赖服务端页面提前水合好的项目详情与消息列表；
 * 下游把原始消息投影成 Workbench 需要的消息线程、版本列表和提交动作。
 */
export const ProjectView = ({ projectId }: ProjectViewProps) => {
  const text = appText.workbench.project;
  const queryClient = useQueryClient();

  const projectQuery = useQuery(
    getProjectQueryOptions({ id: projectId })
  );

  const messagesQuery = useQuery({
    ...getMessagesQueryOptions({
      projectId,
    }),
    refetchInterval: (query) => {
      // 只有存在进行中的任务时才维持轮询；任务结束后停止拉取，避免工作台长期空转请求。
      return query.state.data?.some((message) => {
        const status = message.assistantTaskRun?.status;
        return status === "PENDING" || status === "RUNNING";
      })
        ? 2000
        : false;
    },
  });

  const project = projectQuery.data;
  const sourceMessages = messagesQuery.data;

  // 提交成功后直接刷新消息列表，让消息、版本和任务状态都以服务端结果为准。
  const createMessage = useMutation({
    mutationFn: createMessageRequest,
    onSuccess: async () => {
      await queryClient.invalidateQueries({
        queryKey: messagesKeys.list(projectId),
      });
    },
    onError: (error) => {
      if (
        error instanceof ApiClientError &&
        error.code === "TOO_MANY_REQUESTS"
      ) {
        toast.error("请求过于频繁，请稍后再试。");
        return;
      }

      toast.error(error.message);
    },
  });

  if (!project || !sourceMessages) {
    return projectQuery.isError || messagesQuery.isError ? (
      <ProjectRouteFallback mode="error" />
    ) : (
      <ProjectRouteFallback mode="loading" />
    );
  }

  // WorkbenchShell 需要的是工作台视图模型，这里把服务端数据整理成消息线程和版本列表。
  const messages = deriveWorkbenchMessages(sourceMessages);
  const versions = deriveWorkbenchVersions(sourceMessages);
  const promptCount = sourceMessages.filter(
    (message) => message.role === "USER"
  ).length;

  // 新提问与“按同一提示重试”复用同一条提交流程，确保服务端产出的消息/任务结构一致。
  const handleSubmitPrompt = async (value: string) => {
    await createMessage.mutateAsync({
      value,
      projectId,
    });
  };

  return (
    <WorkbenchShell
      scopeId={`project:${projectId}`}
      title={project.name}
      subtitle={formatText(text.subtitle, {
        prompts: promptCount,
        versions: versions.length,
      })}
      homeHref="/"
      versions={versions}
      messages={messages}
      onSubmitPrompt={handleSubmitPrompt}
      onRetryPrompt={handleSubmitPrompt}
      isSubmitting={createMessage.isPending}
      actionsSlot={<UserControl />}
    />
  );
};

```

### src/modules/projects/ui/workbench/utils.ts

```tsx
import { type FileCollection } from "@/types";
import { type WorkbenchFileEntry, type WorkbenchMessage, type WorkbenchSourceMessage, type WorkbenchVersion, type TaskStage, type FileTreeNode, type FileChangeStatus } from "./types";

/**
 * 把数据库里的 `fragment.files` 安全收敛成 Workbench 可消费的文件映射。
 * 这里会丢弃所有非字符串值，避免异常 JSON 结构影响文件树、diff 和预览逻辑。
 * 
 * 把一个未知的value安全地规范成文件集合对象：只有当输入是普通对象时才继续处理，
 * 并且只保留哪些“键和值都为字符串”的条目，最后返回一个可供WorkBench稳定使用的File Collection。
 */
export function normalizeFileCollection(value: unknown): FileCollection {
  if (!value || typeof value !== "object" || Array.isArray(value)) {
    return {};
  }

  const entries = Object.entries(value).filter((entry): entry is [string, string] => {
    const [, content] = entry;
    return typeof content === "string";
  });

  return Object.fromEntries(entries);
}

function mapTaskRunStage(
  stage: NonNullable<WorkbenchSourceMessage["assistantTaskRun"]>["stage"]
): TaskStage {
  switch (stage) {
    case "QUEUED":
      return "queued";
    case "SANDBOX":
      return "sandbox";
    case "GENERATING":
      return "generating";
    case "RETRYING":
      return "retrying";
    case "FINALIZING":
      return "finalizing";
    case "COMPLETED":
      return "completed";
    case "FAILED":
    case "TIMEOUT":
      return "failed";
    default:
      return "generating";
  }
}

/**
 * 将后端消息映射成工作台展示阶段。
 * 当前工作台只根据结构化任务状态和消息结果类型决定展示阶段。
 */
export function getTaskStage(message: WorkbenchSourceMessage): TaskStage {
  if (message.role === "USER") {
    return "completed";
  }

  if (message.assistantTaskRun?.stage) {
    return mapTaskRunStage(message.assistantTaskRun.stage);
  }

  if (message.type === "ERROR") {
    return "failed";
  }

  if (message.fragment && message.type === "RESULT") {
    return "completed";
  }

  return "generating";
}

/**
 * 把服务端消息投影成消息线程可直接消费的结构。
 * 这里补出 `stage`、`versionId` 和 `sourcePrompt`，
 * 让 Workbench 不必在多个组件里重复理解底层 message/taskRun 关系。
 *
 * 具体产出的数据结构示意：
 * ```ts
 * [
 *   {
 *     id: string;
 *     content: string;
 *     role: "USER" | "ASSISTANT";
 *     type: "RESULT" | "ERROR";
 *     createdAt: Date;
 *     fragment: {
 *       id: string;
 *       messageId: string;
 *       sandboxUrl: string;
 *       sandboxId?: string | null;
 *       title: string;
 *       files: unknown;
 *       basedOnFragmentId?: string | null;
 *       taskRunId?: string | null;
 *       createdAt: Date;
 *       updatedAt: Date;
 *     } | null;
 *     assistantTaskRun: {
 *       id: string;
 *       stage:
 *         | "QUEUED"
 *         | "SANDBOX"
 *         | "GENERATING"
 *         | "RETRYING"
 *         | "FINALIZING"
 *         | "COMPLETED"
 *         | "FAILED"
 *         | "TIMEOUT";
 *       attempt: number;
 *       basedOnFragmentId?: string | null;
 *       requestMessage?: {
 *         id: string;
 *         content: string;
 *       } | null;
 *     } | null;
 *     sourcePrompt?: string; // assistant 消息时，取 assistantTaskRun.requestMessage.content
 *     stage:
 *       | "queued"
 *       | "sandbox"
 *       | "generating"
 *       | "retrying"
 *       | "finalizing"
 *       | "failed"
 *       | "completed";
 *     versionId?: string; // 有 fragment 时等于 fragment.id
 *   }
 * ]
 * ```
 *
 * 其中新增字段的来源是：
 * - `sourcePrompt`：只有 assistant 消息才会补，值来自触发这次回复的用户 prompt
 * - `stage`：由 `role`、`type`、`assistantTaskRun.stage`、`fragment` 综合推导出的前端展示阶段
 * - `versionId`：如果这条消息产出了 fragment，就把 fragment.id 提出来给版本面板和线程联动使用
 */
export function deriveWorkbenchMessages(
  messages: WorkbenchSourceMessage[]
): WorkbenchMessage[] {
  return messages.map((message) => {
    return {
      ...message,
      sourcePrompt:
        message.role === "ASSISTANT"
          ? message.assistantTaskRun?.requestMessage?.content
          : undefined,
      stage: getTaskStage(message),
      versionId: message.fragment?.id,
    };
  });
}

/**
 * 从消息时间线中提取可切换的版本列表。
 * 只有带 fragment 的 assistant 成功结果才算一个版本；版本顺序直接复用当前消息顺序。
 *
 * 具体产出的数据结构示意：
 * ```ts
 * [
 *   {
 *     id: string; // fragment.id，作为版本主键
 *     messageId: string; // 产出这个版本的 assistant 消息 id
 *     sequence: number; // 从 1 开始的顺序号
 *     label: string; // 例如 "V1"、"V2"
 *     title: string; // fragment.title
 *     summary: string; // assistant 消息正文
 *     createdAt: Date; // assistant 消息创建时间
 *     previewUrl: string; // fragment.sandboxUrl
 *     sandboxId: string | null;
 *     basedOnVersionId: string | null; // fragment.basedOnFragmentId
 *     taskRunId: string | null; // fragment.taskRunId
 *     files: {
 *       [filePath: string]: string;
 *     }; // 从 fragment.files 里清洗后的纯字符串文件映射
 *   }
 * ]
 * ```
 *
 * 这里会做两件事：
 * - 先过滤：只保留 `role === "ASSISTANT" && type === "RESULT" && fragment != null` 的消息
 * - 再聚合：把消息、fragment、taskRun 里和“版本”相关的字段收拢成一条 `WorkbenchVersion`
 */
export function deriveWorkbenchVersions(
  messages: WorkbenchSourceMessage[]
): WorkbenchVersion[] {
  return messages
    .filter(
      (message): message is WorkbenchSourceMessage & { fragment: NonNullable<WorkbenchSourceMessage["fragment"]> } =>
        message.role === "ASSISTANT" &&
        message.type === "RESULT" &&
        Boolean(message.fragment)
    )
    .map((message, index) => ({
      id: message.fragment.id,
      messageId: message.id,
      sequence: index + 1,
      label: `V${index + 1}`,
      title: message.fragment.title,
      summary: message.content,
      createdAt: message.createdAt,
      previewUrl: message.fragment.sandboxUrl,
      sandboxId: message.fragment.sandboxId ?? null,
      basedOnVersionId: message.fragment.basedOnFragmentId ?? null,
      taskRunId: message.fragment.taskRunId ?? null,
      files: normalizeFileCollection(message.fragment.files),
    }));
}

/**
 * diff 模式默认与当前版本的上一个稳定版本比较；
 * 若当前就是第一个版本，则没有可比较对象。
 */
export function getDefaultComparisonVersionId(
  versions: WorkbenchVersion[],
  activeVersionId: string | null
) {
  if (!activeVersionId) {
    return null;
  }

  const activeIndex = versions.findIndex((version) => version.id === activeVersionId);

  if (activeIndex <= 0) {
    return null;
  }

  return versions[activeIndex - 1]?.id ?? null;
}

//根据文件路径，推断这个文件应该用什么“语言类型”来显示。
export function getLanguageFromPath(path: string) {
  const extension = path.split(".").pop()?.toLowerCase();

  switch (extension) {
    case "ts":
    case "tsx":
      return "typescript";
    case "js":
    case "jsx":
      return "javascript";
    case "json":
      return "json";
    case "css":
      return "css";
    case "md":
      return "markdown";
    case "html":
      return "html";
    default:
      return extension || "text";
  }
}

//比较“当前版本文件内容”和“对比版本文件内容”，判断这个文件发生了什么变化。
export function getFileChangeStatus(
  currentContent: string | undefined,
  comparisonContent: string | undefined
): FileChangeStatus {
  if (currentContent !== undefined && comparisonContent === undefined) {
    return "added";
  }

  if (currentContent === undefined && comparisonContent !== undefined) {
    return "removed";
  }

  if (currentContent !== comparisonContent) {
    return "modified";
  }

  return "unchanged";
}

/**
 * 把当前版本与对比版本的文件集合拉平成列表。
 * 这里会合并两边的路径集合，确保新增、删除、修改的文件都能在 diff 视图里出现。
 * 
 * 也就是：把“当前版本文件集合”和“对比版本文件集合”
 * 合并成一份可供Workbench文件列表/Diff面板直接使用的文件条目数组
 * 输入：两个版本的文件字典
 * 输出：一个排好序、带语言类型、带变更状态、带两边内容的文件列表
 */
export function deriveFileEntries(
  currentFiles: FileCollection,
  comparisonFiles?: FileCollection
): WorkbenchFileEntry[] {
  //把“当前版本里的所有文件路径”和“对比版本里的所有文件路径”合并起来，并去重。
  const filePaths = new Set([
    ...Object.keys(currentFiles),
    ...Object.keys(comparisonFiles || {}),
  ]);
  
  //转成数组并排序
  //把每个路径映射成 WorkbenchFileEntry
  return Array.from(filePaths)
    .sort((left, right) => left.localeCompare(right))
    .map((path) => {
      const currentContent = currentFiles[path];
      const baselineContent = comparisonFiles?.[path];

      return {
        path,
        language: getLanguageFromPath(path),
        status: getFileChangeStatus(currentContent, baselineContent),
        currentContent: currentContent ?? null,
        comparisonContent: baselineContent ?? null,
      };
    });
}

/**
 * 把扁平文件路径转换成文件树，供代码面板左侧导航使用。
 * 节点会在构建完成后统一排序，保证文件夹优先、同层按名称稳定排列。
 */
export function buildFileTree(entries: WorkbenchFileEntry[]): FileTreeNode[] {
  const root: FileTreeNode[] = [];

  for (const entry of entries) {
    const segments = entry.path.split("/");
    insertEntry(root, segments, entry, "");
  }

  const sortNodes = (nodes: FileTreeNode[]) => {
    nodes.sort((left, right) => {
      if (left.type !== right.type) {
        return left.type === "folder" ? -1 : 1;
      }

      return left.name.localeCompare(right.name);
    });

    nodes.forEach((node) => sortNodes(node.children));
  };

  sortNodes(root);

  return root;
}

function insertEntry(
  nodes: FileTreeNode[],
  segments: string[],
  entry: WorkbenchFileEntry,
  parentPath: string
) {
  const [segment, ...restSegments] = segments;

  if (!segment) {
    return;
  }

  const currentPath = parentPath ? `${parentPath}/${segment}` : segment;
  const isFile = restSegments.length === 0;
  let currentNode = nodes.find((node) => node.name === segment);

  if (!currentNode) {
    currentNode = {
      id: currentPath,
      name: segment,
      path: currentPath,
      type: isFile ? "file" : "folder",
      status: isFile ? entry.status : undefined,
      children: [],
    };

    nodes.push(currentNode);
  }

  if (isFile) {
    currentNode.type = "file";
    currentNode.status = entry.status;
    return;
  }

  currentNode.type = "folder";
  insertEntry(currentNode.children, restSegments, entry, currentPath);
}

/**
 * 递归过滤文件树。
 * 文件命中时直接保留；文件夹命中时保留整个祖先链，方便搜索结果仍然能在树中定位路径。
 */
export function filterFileTree(nodes: FileTreeNode[], query: string): FileTreeNode[] {
  if (!query) {
    return nodes;
  }

  const normalizedQuery = query.trim().toLowerCase();

  return nodes
    .map((node) => {
      if (node.type === "file") {
        return node.path.toLowerCase().includes(normalizedQuery) ? node : null;
      }

      const filteredChildren = filterFileTree(node.children, normalizedQuery);
      const folderMatches = node.path.toLowerCase().includes(normalizedQuery);

      if (folderMatches || filteredChildren.length > 0) {
        return {
          ...node,
          children: filteredChildren,
        };
      }

      return null;
    })
    .filter((node): node is FileTreeNode => Boolean(node));
}

export function getFirstVisibleFilePath(nodes: FileTreeNode[]): string | null {
  for (const node of nodes) {
    if (node.type === "file") {
      return node.path;
    }

    const firstChildFilePath = getFirstVisibleFilePath(node.children);

    if (firstChildFilePath) {
      return firstChildFilePath;
    }
  }

  return null;
}

export function getTopLevelFolderPaths(nodes: FileTreeNode[]) {
  return nodes
    .filter((node) => node.type === "folder")
    .map((node) => node.path);
}

/**
 * 统计当前文件列表里各类 diff 状态的数量，供工具栏展示汇总信息。
 */
export function formatStatusCount(entries: WorkbenchFileEntry[]) {
  return entries.reduce(
    (accumulator, entry) => {
      accumulator[entry.status] += 1;
      return accumulator;
    },
    {
      added: 0,
      modified: 0,
      removed: 0,
      unchanged: 0,
    } satisfies Record<FileChangeStatus, number>
  );
}

```

### src/modules/projects/ui/workbench/workbench-shell.tsx

```tsx
"use client";

import { useEffect, useMemo, type ReactNode } from "react";
import {
  ResizableHandle,
  ResizablePanel,
  ResizablePanelGroup,
} from "@/components/ui/resizable";
import { appText } from "@/lib/app-text";
import { type WorkbenchMessage, type WorkbenchVersion } from "./types";
import {
  getDefaultComparisonVersionId,
  getTopLevelFolderPaths,
  deriveFileEntries,
  buildFileTree,
} from "./utils";
import { useWorkbenchStore } from "./store";
import { cn } from "@/lib/utils";
import { WorkbenchHeader } from "./workbench-header";
import { WorkbenchPreviewPane } from "./workbench-preview-pane";
import { WorkbenchFilePane } from "./workbench-file-pane";
import { WorkbenchMessageThread } from "./workbench-message-thread";
import { PromptComposer } from "./prompt-composer";

interface WorkbenchShellProps {
  scopeId: string;
  title: string;
  subtitle?: string;
  homeHref: string;
  versions: WorkbenchVersion[];
  messages: WorkbenchMessage[];
  onSubmitPrompt?: (value: string) => Promise<void> | void;
  onRetryPrompt?: (value: string) => Promise<void> | void;
  isSubmitting?: boolean;
  readOnlyLabel?: string;
  actionsSlot?: ReactNode;
}

/**
 * Workbench 的总装容器。
 * 上游传入已经投影好的消息和版本数据；这里负责把它们接到持久化的本地 UI 状态上，
 * 组合出消息线程、预览区、代码区以及版本切换/对比行为。
 */
export const WorkbenchShell = ({
  actionsSlot,
  homeHref,
  isSubmitting = false,
  messages,
  onRetryPrompt,
  onSubmitPrompt,
  readOnlyLabel,
  scopeId,
  subtitle,
  title,
  versions,
}: WorkbenchShellProps) => {
  const text = appText.workbench;
  const scope = useWorkbenchStore((state) => state.scopes[scopeId] ?? null);
  const ensureScope = useWorkbenchStore((state) => state.ensureScope);
  const setLayout = useWorkbenchStore((state) => state.setLayout);
  const setActiveVersion = useWorkbenchStore((state) => state.setActiveVersion);
  const setComparisonVersion = useWorkbenchStore(
    (state) => state.setComparisonVersion
  );
  const setSelectedFile = useWorkbenchStore((state) => state.setSelectedFile);
  const setActiveContentMode = useWorkbenchStore(
    (state) => state.setActiveContentMode
  );
  const setViewMode = useWorkbenchStore((state) => state.setViewMode);

  // scope 里的选择状态会持久化到本地，因此路由回访或版本变化后都要有可靠的兜底版本。
  const latestVersion = versions.at(-1) ?? null;
  const activeVersion =
    versions.find((version) => version.id === scope?.activeVersionId) ?? latestVersion;
  const defaultComparisonVersionId = getDefaultComparisonVersionId(
    versions,
    activeVersion?.id ?? null
  );
  const comparisonVersion =
    versions.find((version) => version.id === scope?.comparisonVersionId) ??
    versions.find((version) => version.id === defaultComparisonVersionId) ??
    null;
  const latestStableVersionId = latestVersion?.id ?? null;

  // 代码面板和 diff 面板都消费同一份文件条目，只在依赖版本或视图模式变化时重新计算。
  const fileEntries = useMemo(
    () =>
      deriveFileEntries(
        activeVersion?.files ?? {},
        scope?.viewMode === "diff" ? comparisonVersion?.files : undefined
      ),
    [activeVersion, comparisonVersion, scope?.viewMode]
  );

  useEffect(() => {
    // 这里专门负责初始化和修复持久化 scope：
    // 首次进入项目时建立默认状态；项目版本变化后把失效的选项收敛回合法值。
    if (!scope) {
      const initialFiles = deriveFileEntries(latestVersion?.files ?? {});
      const initialTree = buildFileTree(initialFiles);

      ensureScope(scopeId, {
        activeVersionId: latestVersion?.id ?? null,
        comparisonVersionId: defaultComparisonVersionId,
        selectedFilePath: initialFiles[0]?.path ?? null,
        expandedFolders: getTopLevelFolderPaths(initialTree),
      });
      return;
    }

    if (scope.viewMode === "diff" && !comparisonVersion) {
      // 没有可比较版本时强制退回普通代码视图，避免 diff 面板落在空状态。
      setViewMode(scopeId, "code");
    }

    if (activeVersion?.id && scope.activeVersionId !== activeVersion.id) {
      setActiveVersion(scopeId, activeVersion.id);
    }

    if (scope.comparisonVersionId !== defaultComparisonVersionId) {
      setComparisonVersion(scopeId, defaultComparisonVersionId);
    }

    if (
      fileEntries.length > 0 &&
      !fileEntries.some((entry) => entry.path === scope.selectedFilePath)
    ) {
      // 当前选中文件在新版本里不存在时，自动切到第一项有效文件。
      setSelectedFile(scopeId, fileEntries[0]?.path ?? null);
    }
  }, [
    activeVersion,
    comparisonVersion,
    defaultComparisonVersionId,
    ensureScope,
    fileEntries,
    latestVersion,
    scope,
    scopeId,
    setActiveVersion,
    setComparisonVersion,
    setSelectedFile,
    setViewMode,
  ]);

  // 面板尺寸也走持久化状态，让同一项目下的工作台布局在刷新后保持一致。
  const layout = {
    chat: scope?.layout.chat ?? 28,
    content: scope?.layout.content ?? 72,
  };

  const diffEnabled = scope?.viewMode === "diff" && Boolean(comparisonVersion);
  const activeContentMode = scope?.activeContentMode ?? "preview";

  return (
    <div className="flex h-[100dvh] min-h-0 flex-col overflow-hidden bg-background">
      <WorkbenchHeader
        title={title}
        subtitle={subtitle}
        homeHref={homeHref}
        versions={versions}
        activeVersionId={activeVersion?.id ?? null}
        activeContentMode={activeContentMode}
        onActiveVersionChange={(versionId) => setActiveVersion(scopeId, versionId)}
        onActiveContentModeChange={(mode) => setActiveContentMode(scopeId, mode)}
        diffEnabled={diffEnabled}
        hasComparisonVersion={Boolean(defaultComparisonVersionId)}
        onDiffToggle={(checked) =>
          setViewMode(scopeId, checked ? "diff" : "code")
        }
        actionsSlot={actionsSlot}
      />

      <ResizablePanelGroup
        direction="horizontal"
        className="min-h-0 flex-1"
        onLayout={([chat, content]) =>
          setLayout(scopeId, { chat, content })
        }
      >
        <ResizablePanel
          defaultSize={layout.chat}
          minSize={22}
          className="min-h-0"
        >
          <div className="flex h-full min-h-0 flex-col bg-background">
            <WorkbenchMessageThread
              messages={messages}
              activeVersionId={activeVersion?.id ?? null}
              stableVersionId={latestStableVersionId}
              onSelectVersion={(versionId) => setActiveVersion(scopeId, versionId)}
              onRetryPrompt={onRetryPrompt}
            />

            <div className="border-t bg-background p-3">
              <PromptComposer
                onSubmit={onSubmitPrompt}
                isPending={isSubmitting}
                readOnlyLabel={readOnlyLabel}
                disabled={!onSubmitPrompt}
              />
            </div>
          </div>
        </ResizablePanel>

        <ResizableHandle />

        <ResizablePanel
          defaultSize={layout.content}
          minSize={40}
          className="min-h-0"
        >
          <div className="relative h-full min-h-0 bg-background">
            <div
              className={cn(
                "absolute inset-0 min-h-0 transition-opacity",
                activeContentMode === "preview"
                  ? "pointer-events-auto opacity-100"
                  : "pointer-events-none opacity-0"
              )}
              aria-hidden={activeContentMode !== "preview"}
            >
              {/* 预览层保持挂载，仅通过透明度和事件穿透切换，可避免 iframe 来回重载。 */}
              <WorkbenchPreviewPane
                previewUrl={activeVersion?.previewUrl ?? null}
                title={
                  activeVersion
                    ? `${activeVersion.label} · ${activeVersion.title}`
                    : text.preview.emptyTitle
                }
              />
            </div>

            {activeContentMode === "code" && (
              <div className="absolute inset-0 min-h-0">
                <WorkbenchFilePane
                  scopeId={scopeId}
                  rootName={title}
                  activeVersion={activeVersion}
                  comparisonVersion={comparisonVersion}
                />
              </div>
            )}
          </div>
        </ResizablePanel>
      </ResizablePanelGroup>
    </div>
  );
};

```

### src/modules/projects/ui/workbench/workbench-message-thread.tsx

```tsx
"use client";

import { useEffect, useMemo, useRef, useState, type ReactNode } from "react";
import { format } from "date-fns";
import {
  Clock3Icon,
  CopyIcon,
  CpuIcon,
  GitBranchPlusIcon,
  HistoryIcon,
  RefreshCcwIcon,
} from "lucide-react";
import { toast } from "sonner";
import { Hint } from "@/components/hint";
import { Badge } from "@/components/ui/badge";
import { Button, buttonVariants } from "@/components/ui/button";
import { Card } from "@/components/ui/card";
import { appText, formatText } from "@/lib/app-text";
import { APP_NAME } from "@/lib/branding";
import { formatPendingDuration } from "@/lib/format-pending-duration";
import { cn } from "@/lib/utils";
import { type TaskStage, type WorkbenchMessage } from "./types";

interface WorkbenchMessageThreadProps {
  messages: WorkbenchMessage[];
  activeVersionId: string | null;
  stableVersionId: string | null;
  onSelectVersion: (versionId: string) => void;
  onRetryPrompt?: (prompt: string) => Promise<void> | void;
}

const STAGE_ORDER: TaskStage[] = [
  "queued",
  "sandbox",
  "generating",
  "retrying",
  "finalizing",
];

const messageText = appText.workbench.messages;

/**
 * 工作台左侧的消息时间线。
 * 它同时承担三件事：展示对话、展示任务阶段/版本卡片，以及在用户停留底部时自动跟随最新进度。
 */
export const WorkbenchMessageThread = ({
  activeVersionId,
  messages,
  onRetryPrompt,
  onSelectVersion,
  stableVersionId,
}: WorkbenchMessageThreadProps) => {
  const scrollViewportRef = useRef<HTMLDivElement>(null);
  const shouldAutoFollowRef = useRef(true);
  const hasInitializedScrollRef = useRef(false);
  const [now, setNow] = useState(() => Date.now());

  // 只提取会影响滚动跟随的关键字段，避免无关 render 触发重新滚到底部。
  const latestMessageSignature = useMemo(() => {
    const lastMessage = messages.at(-1);

    if (!lastMessage) {
      return "empty";
    }

    return [
      messages.length,
      lastMessage.id,
      lastMessage.stage,
      lastMessage.versionId ?? "",
      lastMessage.content,
    ].join(":");
  }, [messages]);

  useEffect(() => {
    const viewport = scrollViewportRef.current;

    if (!viewport) {
      return;
    }

    const distanceToBottom =
      viewport.scrollHeight - viewport.clientHeight - viewport.scrollTop;

    if (distanceToBottom <= 120) {
      shouldAutoFollowRef.current = true;
    }
  }, []);

  useEffect(() => {
    const viewport = scrollViewportRef.current;

    if (!viewport) {
      return;
    }

    // 用户仍停留在底部附近时，新的消息/阶段更新会自动跟随；
    // 如果用户已经上滑查看历史，则保留当前位置，不强行打断阅读。
    if (!hasInitializedScrollRef.current || shouldAutoFollowRef.current) {
      const behavior = hasInitializedScrollRef.current ? "smooth" : "auto";

      window.requestAnimationFrame(() => {
        viewport.scrollTo({
          top: viewport.scrollHeight,
          behavior,
        });
        shouldAutoFollowRef.current = true;
      });
    }

    hasInitializedScrollRef.current = true;
  }, [latestMessageSignature]);

  useEffect(() => {
    // 进行中的任务会每秒刷新一次等待时长；这层定时器只服务展示，不影响真实任务状态。
    const timer = window.setInterval(() => {
      setNow(Date.now());
    }, 1000);

    return () => window.clearInterval(timer);
  }, []);

  const copyPrompt = async (prompt?: string) => {
    if (!prompt) {
      return;
    }

    await navigator.clipboard.writeText(prompt);
    toast.success(messageText.copySuccess);
  };

  return (
    <div className="flex h-full min-h-0 flex-col">
      <div
        ref={scrollViewportRef}
        className="min-h-0 flex-1 space-y-4 overflow-y-auto overscroll-contain px-3 py-5"
        onScroll={(event) => {
          const viewport = event.currentTarget;
          const distanceToBottom =
            viewport.scrollHeight - viewport.clientHeight - viewport.scrollTop;

          shouldAutoFollowRef.current = distanceToBottom <= 120;
        }}
      >
        {messages.map((message) =>
          message.role === "USER" ? (
            <div key={message.id} className="flex justify-end pl-12">
              <Card className="max-w-[88%] rounded-[18px_18px_0_18px] border-none bg-primary/90 p-3 text-primary-foreground shadow-sm">
                {message.content}
              </Card>
            </div>
          ) : (
            <div key={message.id} className="space-y-3 pr-8">
              <div className="flex items-center gap-2 px-1">
                <CpuIcon className="size-4 text-muted-foreground" />
                <span className="text-sm font-medium">{APP_NAME}</span>
                <span className="text-xs text-muted-foreground">
                  {format(message.createdAt, "yyyy/MM/dd HH:mm")}
                </span>
              </div>

              <Card
                className={cn(
                  "rounded-[0_18px_18px_18px] border bg-card/90 p-4 shadow-sm",
                  message.stage === "failed" && "border-destructive/40"
                )}
              >
                <div className="space-y-2">
                  <Badge
                    variant={
                      message.stage === "completed"
                        ? "secondary"
                        : message.stage === "failed"
                          ? "destructive"
                          : "outline"
                    }
                  >
                    {messageText.stage[message.stage]}
                  </Badge>
                  <p className="text-sm leading-6">{message.content}</p>

                  {message.stage !== "completed" && (
                    // 等待时长按消息创建时间计算，是对“当前这轮生成已等待多久”的近似展示。
                    <div className="flex items-center gap-1.5 text-xs text-muted-foreground">
                      <Clock3Icon className="size-3.5 shrink-0" />
                      <span>
                        {formatText(messageText.waiting, {
                          duration: formatPendingDuration(message.createdAt, now),
                        })}
                      </span>
                    </div>
                  )}
                </div>

                {message.versionId && (
                  <button
                    className={cn(
                      "mt-4 flex w-full items-center justify-between rounded-xl border bg-muted/40 px-3 py-3 text-left transition-colors hover:bg-muted",
                      activeVersionId === message.versionId &&
                        "border-primary bg-primary/10"
                    )}
                    onClick={() => onSelectVersion(message.versionId!)}
                  >
                    <div className="space-y-1">
                      <div className="flex items-center gap-2">
                        <GitBranchPlusIcon className="size-4" />
                        <span className="text-sm font-medium">
                          {messageText.versionCard}
                        </span>
                        {activeVersionId === message.versionId && (
                          <Badge variant="secondary">{messageText.activeVersion}</Badge>
                        )}
                      </div>
                      <p className="text-xs text-muted-foreground">
                        {format(message.createdAt, "yyyy/MM/dd HH:mm")}
                      </p>
                    </div>

                    <span
                      className={cn(
                        buttonVariants({
                          variant: "ghost",
                          size: "sm",
                        }),
                        "pointer-events-none"
                      )}
                    >
                      {activeVersionId === message.versionId
                        ? messageText.viewing
                        : messageText.openVersion}
                    </span>
                  </button>
                )}

                {(message.stage === "failed" ||
                  STAGE_ORDER.includes(message.stage)) && (
                  // 失败态和进行中阶段都会保留快捷动作，方便用户复制 prompt、重试或切回稳定版本。
                  <div className="mt-4">
                    <TaskActions
                      message={message}
                      stableVersionId={stableVersionId}
                      onRetryPrompt={onRetryPrompt}
                      onSelectVersion={onSelectVersion}
                      onCopyPrompt={copyPrompt}
                    />
                  </div>
                )}
              </Card>
            </div>
          )
        )}
      </div>
    </div>
  );
};

interface TaskActionsProps {
  message: WorkbenchMessage;
  stableVersionId: string | null;
  onSelectVersion: (versionId: string) => void;
  onRetryPrompt?: (prompt: string) => Promise<void> | void;
  onCopyPrompt: (prompt?: string) => Promise<void>;
}

interface TaskActionButtonProps {
  label: string;
  onClick: () => void;
  children: ReactNode;
}

const TaskActionButton = ({
  children,
  label,
  onClick,
}: TaskActionButtonProps) => {
  return (
    <Hint text={label} side="top">
      <Button
        variant="outline"
        size="icon"
        className="size-9 rounded-full bg-background/85"
        aria-label={label}
        onClick={onClick}
      >
        {children}
      </Button>
    </Hint>
  );
};

const TaskActions = ({
  message,
  onCopyPrompt,
  onRetryPrompt,
  onSelectVersion,
  stableVersionId,
}: TaskActionsProps) => {
  return (
    <div className="flex flex-wrap gap-2">
      {message.sourcePrompt && (
        <TaskActionButton
          label={messageText.copyPrompt}
          onClick={() => onCopyPrompt(message.sourcePrompt)}
        >
          <CopyIcon className="size-4" />
        </TaskActionButton>
      )}

      {message.sourcePrompt && onRetryPrompt && (
        <TaskActionButton
          label={messageText.retryPrompt}
          onClick={() => onRetryPrompt(message.sourcePrompt!)}
        >
          <RefreshCcwIcon className="size-4" />
        </TaskActionButton>
      )}

      {stableVersionId && (
        // 稳定版本由上游根据当前版本列表决定，这里只负责提供快速跳转入口。
        <TaskActionButton
          label={messageText.viewStable}
          onClick={() => onSelectVersion(stableVersionId)}
        >
          <HistoryIcon className="size-4" />
        </TaskActionButton>
      )}
    </div>
  );
};

```

### src/modules/projects/ui/workbench/workbench-preview-pane.tsx

```tsx
"use client";

import { useEffect, useState } from "react";
import { RefreshCcwIcon } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Hint } from "@/components/hint";
import { appText } from "@/lib/app-text";

interface WorkbenchPreviewPaneProps {
  previewUrl: string | null;
  title?: string;
}

/**
 * Workbench 的预览面板。
 * 上游传入当前选中版本的 `previewUrl`；这里负责 iframe 装载、刷新和空状态展示。
 */
export const WorkbenchPreviewPane = ({
  previewUrl,
  title,
}: WorkbenchPreviewPaneProps) => {
  const text = appText.workbench.preview;
  const [frameKey, setFrameKey] = useState(0);
  const [isLoading, setIsLoading] = useState(Boolean(previewUrl));

  useEffect(() => {
    // 切换版本或手动刷新时都重新进入 loading 态，直到 iframe 完成加载。
    setIsLoading(Boolean(previewUrl));
  }, [frameKey, previewUrl]);

  if (!previewUrl) {
    return (
      <div className="flex h-full items-center justify-center border-l border-r bg-muted/20">
        <div className="max-w-sm space-y-2 text-center">
          <p className="text-sm font-medium">{text.emptyTitle}</p>
          <p className="text-sm text-muted-foreground">{text.emptyDescription}</p>
        </div>
      </div>
    );
  }

  return (
    <div className="flex h-full flex-col border-l border-r bg-background">
      <div className="flex items-center gap-2 border-b bg-sidebar/60 px-3 py-2">
        <div className="min-w-0 flex-1">
          <p className="truncate text-sm font-medium">{title ?? text.preview}</p>
          <p className="truncate text-xs text-muted-foreground">{previewUrl}</p>
        </div>

        <Hint text={text.refresh} side="bottom">
          <Button
            size="icon"
            variant="outline"
            onClick={() => setFrameKey((previous) => previous + 1)}
          >
            <RefreshCcwIcon className="size-4" />
          </Button>
        </Hint>
      </div>

      <div className="relative min-h-0 flex-1 bg-white">
        {isLoading && (
          <div className="absolute inset-0 z-10 flex items-center justify-center bg-background/88 backdrop-blur-sm">
            <div className="max-w-sm space-y-2 px-6 text-center">
              <p className="text-sm font-medium">{text.loadingTitle}</p>
              <p className="text-sm text-muted-foreground">
                {text.loadingDescription}
              </p>
            </div>
          </div>
        )}

        <iframe
          key={frameKey}
          className="h-full w-full bg-white"
          // 预览需要运行页面脚本并保留同源访问能力，但仍然限制在 iframe 沙箱内。
          sandbox="allow-forms allow-scripts allow-same-origin"
          loading="eager"
          src={previewUrl}
          title={title ?? text.preview}
          onLoad={() => setIsLoading(false)}
        />
      </div>
    </div>
  );
};

```

### src/modules/projects/ui/workbench/workbench-file-pane.tsx

```tsx
"use client";

import { useEffect, useMemo, useState } from "react";
import Editor, { DiffEditor } from "@monaco-editor/react";
import { useTheme } from "next-themes";
import {
  ChevronDownIcon,
  ChevronRightIcon,
  CopyCheckIcon,
  CopyIcon,
  FileCode2Icon,
  FileIcon,
  FolderIcon,
  SearchIcon,
} from "lucide-react";
import { toast } from "sonner";
import { Badge } from "@/components/ui/badge";
import { Button } from "@/components/ui/button";
import { Hint } from "@/components/hint";
import { Input } from "@/components/ui/input";
import { appText, formatText } from "@/lib/app-text";
import {
  ResizableHandle,
  ResizablePanel,
  ResizablePanelGroup,
} from "@/components/ui/resizable";
import { cn } from "@/lib/utils";
import { type FileChangeStatus, type FileTreeNode, type WorkbenchVersion } from "./types";
import {
  buildFileTree,
  deriveFileEntries,
  filterFileTree,
  getFirstVisibleFilePath,
  formatStatusCount,
} from "./utils";
import { useWorkbenchStore } from "./store";

interface WorkbenchFilePaneProps {
  scopeId: string;
  rootName: string;
  activeVersion: WorkbenchVersion | null;
  comparisonVersion: WorkbenchVersion | null;
}

const STATUS_VARIANTS: Record<
  FileChangeStatus,
  "default" | "secondary" | "destructive" | "outline"
> = {
  added: "default",
  modified: "secondary",
  removed: "destructive",
  unchanged: "outline",
};

const codeText = appText.workbench.code;

/**
 * Workbench 的代码/差异查看面板。
 * 上游传入当前版本和对比版本；这里负责把版本文件投影成搜索树、选中文件和 Monaco 只读视图。
 */
export const WorkbenchFilePane = ({
  activeVersion,
  comparisonVersion,
  rootName,
  scopeId,
}: WorkbenchFilePaneProps) => {
  const { resolvedTheme } = useTheme();
  const [search, setSearch] = useState("");
  const [copied, setCopied] = useState(false);
  const scope = useWorkbenchStore(
    (state) => state.scopes[scopeId] ?? null
  );
  const setFilePaneSize = useWorkbenchStore((state) => state.setFilePaneSize);
  const setSelectedFile = useWorkbenchStore((state) => state.setSelectedFile);
  const toggleFolder = useWorkbenchStore((state) => state.toggleFolder);
  const selectedFilePath = scope?.selectedFilePath ?? null;
  const expandedFolders = scope?.expandedFolders ?? [];
  const viewMode = scope?.viewMode ?? "code";
  const filePaneSize = scope?.filePaneSize ?? 28;

  // 文件列表总是从当前激活版本重新派生；只有 diff 模式才会把对比版本一起纳入。
  const fileEntries = useMemo(
    () =>
      deriveFileEntries(
        activeVersion?.files ?? {},
        viewMode === "diff" ? comparisonVersion?.files : undefined
      ),
    [activeVersion, comparisonVersion, viewMode]
  );

  const filteredTree = useMemo(
    () => filterFileTree(buildFileTree(fileEntries), search),
    [fileEntries, search]
  );
  const firstVisibleFilePath = useMemo(
    () => getFirstVisibleFilePath(filteredTree),
    [filteredTree]
  );
  const selectedEntry = useMemo(
    () => fileEntries.find((entry) => entry.path === selectedFilePath) ?? null,
    [fileEntries, selectedFilePath]
  );
  const statusCount = useMemo(() => formatStatusCount(fileEntries), [fileEntries]);
  const showDiffStatus = viewMode === "diff" && Boolean(comparisonVersion);

  useEffect(() => {
    // 当前选中文件在切换版本或搜索后可能失效，这里自动回退到当前过滤结果里的第一项。
    if (!selectedEntry && firstVisibleFilePath) {
      setSelectedFile(scopeId, firstVisibleFilePath);
    }
  }, [firstVisibleFilePath, scopeId, selectedEntry, setSelectedFile]);

  const copyCurrentContent = async () => {
    if (!selectedEntry?.currentContent) {
      return;
    }

    await navigator.clipboard.writeText(selectedEntry.currentContent);
    setCopied(true);
    toast.success(codeText.copySuccess);
    window.setTimeout(() => setCopied(false), 1200);
  };

  const editorTheme = resolvedTheme === "dark" ? "vs-dark" : "light";
  const sharedEditorOptions = {
    readOnly: true,
    minimap: { enabled: false },
    scrollBeyondLastLine: false,
    fontSize: 13,
    wordWrap: "on" as const,
    overviewRulerBorder: false,
    scrollbar: {
      verticalScrollbarSize: 10,
      horizontalScrollbarSize: 10,
    },
  };

  return (
    <ResizablePanelGroup
      direction="horizontal"
      className="min-h-0 h-full bg-background"
      onLayout={([files]) => setFilePaneSize(scopeId, files)}
    >
      <ResizablePanel
        defaultSize={filePaneSize}
        minSize={18}
        maxSize={45}
        className="min-h-0"
      >
        <aside
          className="flex h-full min-h-0 flex-col border-r bg-sidebar/40"
        >
          <div className="space-y-3 border-b px-3 py-3">
            <div className="relative">
              <SearchIcon className="pointer-events-none absolute left-3 top-1/2 size-4 -translate-y-1/2 text-muted-foreground" />
              <Input
                value={search}
                onChange={(event) => setSearch(event.target.value)}
                placeholder={codeText.searchPlaceholder}
                className="pl-9"
              />
            </div>

            {showDiffStatus && (
              <div className="flex flex-wrap gap-2">
                <StatusBadge status="added" count={statusCount.added} />
                <StatusBadge status="modified" count={statusCount.modified} />
                <StatusBadge status="removed" count={statusCount.removed} />
              </div>
            )}
          </div>

          <div className="flex-1 overflow-y-auto px-2 py-3">
            {filteredTree.length === 0 ? (
              <div className="rounded-xl border border-dashed bg-background px-4 py-6 text-center text-sm text-muted-foreground">
                {codeText.emptySearch}
              </div>
            ) : (
              <div className="space-y-1">
                <div className="space-y-1">
                  <div className="flex items-center gap-2 rounded-lg px-2 py-1.5 text-left text-sm font-medium text-foreground">
                    <ChevronDownIcon className="size-4 text-muted-foreground" />
                    <FolderIcon className="size-4 text-muted-foreground" />
                    <span className="truncate">{rootName}</span>
                  </div>

                  {filteredTree.map((node) => (
                    <TreeNodeItem
                      key={node.id}
                      depth={1}
                      expandedFolders={expandedFolders}
                      forceExpanded={Boolean(search)}
                      node={node}
                      onSelectFile={(path) => setSelectedFile(scopeId, path)}
                      onToggleFolder={(path) => toggleFolder(scopeId, path)}
                      selectedFilePath={selectedFilePath}
                      showStatusBadge={showDiffStatus}
                    />
                  ))}
                </div>
              </div>
            )}
          </div>
        </aside>
      </ResizablePanel>

      <ResizableHandle withHandle />

      <ResizablePanel defaultSize={100 - filePaneSize} minSize={40} className="min-h-0">
        <section className="flex h-full min-h-0 flex-1 flex-col">
          {selectedEntry ? (
            <>
              <div className="flex items-center gap-3 border-b bg-sidebar/40 px-4 py-2">
                <div className="min-w-0 flex-1">
                  <div className="flex items-center gap-2">
                    <FileCode2Icon className="size-4 text-muted-foreground" />
                    <p className="truncate text-sm font-medium">{selectedEntry.path}</p>
                    {showDiffStatus && (
                      <Badge variant={STATUS_VARIANTS[selectedEntry.status]}>
                        {codeText.status[selectedEntry.status]}
                      </Badge>
                    )}
                  </div>
                  <p className="truncate text-xs text-muted-foreground">
                    {viewMode === "diff" && comparisonVersion
                      ? formatText(codeText.diffHint, {
                          current: activeVersion?.label ?? "-",
                          baseline: comparisonVersion.label,
                        })
                      : codeText.readOnlyHint}
                  </p>
                </div>

                <Hint text={codeText.copy} side="bottom">
                  <Button
                    variant="outline"
                    size="icon"
                    onClick={copyCurrentContent}
                    disabled={copied || !selectedEntry.currentContent}
                  >
                    {copied ? <CopyCheckIcon /> : <CopyIcon />}
                  </Button>
                </Hint>
              </div>

              <div className="min-h-0 flex-1">
                {viewMode === "diff" && comparisonVersion ? (
                  // diff 模式使用左右对比编辑器；普通模式保持单文件只读视图。
                  <DiffEditor
                    height="100%"
                    language={selectedEntry.language}
                    original={selectedEntry.comparisonContent ?? ""}
                    modified={selectedEntry.currentContent ?? ""}
                    theme={editorTheme}
                    options={{
                      ...sharedEditorOptions,
                      renderSideBySide: true,
                      renderOverviewRuler: false,
                    }}
                  />
                ) : (
                  <Editor
                    height="100%"
                    language={selectedEntry.language}
                    value={selectedEntry.currentContent ?? ""}
                    theme={editorTheme}
                    options={sharedEditorOptions}
                  />
                )}
              </div>
            </>
          ) : (
            <div className="flex h-full items-center justify-center px-6">
              <div className="max-w-sm space-y-2 text-center">
                <p className="text-sm font-medium">{codeText.emptyTitle}</p>
                <p className="text-sm text-muted-foreground">
                  {codeText.emptyDescription}
                </p>
              </div>
            </div>
          )}
        </section>
      </ResizablePanel>
    </ResizablePanelGroup>
  );
};

interface TreeNodeItemProps {
  node: FileTreeNode;
  depth: number;
  selectedFilePath: string | null;
  expandedFolders: string[];
  forceExpanded: boolean;
  onSelectFile: (path: string) => void;
  onToggleFolder: (path: string) => void;
  showStatusBadge: boolean;
}

const TreeNodeItem = ({
  depth,
  expandedFolders,
  forceExpanded,
  node,
  onSelectFile,
  onToggleFolder,
  selectedFilePath,
  showStatusBadge,
}: TreeNodeItemProps) => {
  const isExpanded = forceExpanded || expandedFolders.includes(node.path);
  const isSelected = selectedFilePath === node.path;

  if (node.type === "folder") {
    return (
      <div className="space-y-1">
        <button
          className="flex w-full items-center gap-2 rounded-lg px-2 py-1.5 text-left text-sm transition-colors hover:bg-accent"
          style={{ paddingLeft: `${depth * 14 + 8}px` }}
          onClick={() => onToggleFolder(node.path)}
        >
          {isExpanded ? (
            <ChevronDownIcon className="size-4 text-muted-foreground" />
          ) : (
            <ChevronRightIcon className="size-4 text-muted-foreground" />
          )}
          <FolderIcon className="size-4 text-muted-foreground" />
          <span className="truncate">{node.name}</span>
        </button>

        {isExpanded &&
          // 搜索命中时 `forceExpanded` 会让整条祖先路径展开，方便直接定位到文件。
          node.children.map((child) => (
            <TreeNodeItem
              key={child.id}
              depth={depth + 1}
              expandedFolders={expandedFolders}
              forceExpanded={forceExpanded}
              node={child}
              onSelectFile={onSelectFile}
              onToggleFolder={onToggleFolder}
              selectedFilePath={selectedFilePath}
              showStatusBadge={showStatusBadge}
            />
          ))}
      </div>
    );
  }

  return (
    <button
      className={cn(
        "flex w-full items-center gap-2 rounded-lg px-2 py-1.5 text-left text-sm transition-colors hover:bg-accent",
        isSelected && "bg-accent text-accent-foreground"
      )}
      style={{ paddingLeft: `${depth * 14 + 12}px` }}
      onClick={() => onSelectFile(node.path)}
    >
      <FileIcon className="size-4 text-muted-foreground" />
      <span className="min-w-0 flex-1 truncate">{node.name}</span>
      {showStatusBadge && node.status && node.status !== "unchanged" && (
        <Badge variant={STATUS_VARIANTS[node.status]} className="shrink-0">
          {codeText.status[node.status]}
        </Badge>
      )}
    </button>
  );
};

interface StatusBadgeProps {
  status: Exclude<FileChangeStatus, "unchanged">;
  count: number;
}

const StatusBadge = ({ count, status }: StatusBadgeProps) => {
  return (
    <Badge variant={STATUS_VARIANTS[status]} className="rounded-full">
      {codeText.status[status]} {count}
    </Badge>
  );
};

```

### src/components/ui/resizable.tsx

```tsx
"use client"

import * as React from "react"
import { GripVerticalIcon } from "lucide-react"
import * as ResizablePrimitive from "react-resizable-panels"

import { cn } from "@/lib/utils"

function ResizablePanelGroup({
  className,
  ...props
}: React.ComponentProps<typeof ResizablePrimitive.PanelGroup>) {
  return (
    <ResizablePrimitive.PanelGroup
      data-slot="resizable-panel-group"
      className={cn(
        "flex h-full w-full data-[panel-group-direction=vertical]:flex-col",
        className
      )}
      {...props}
    />
  )
}

function ResizablePanel({
  ...props
}: React.ComponentProps<typeof ResizablePrimitive.Panel>) {
  return <ResizablePrimitive.Panel data-slot="resizable-panel" {...props} />
}

function ResizableHandle({
  withHandle,
  className,
  ...props
}: React.ComponentProps<typeof ResizablePrimitive.PanelResizeHandle> & {
  withHandle?: boolean
}) {
  return (
    <ResizablePrimitive.PanelResizeHandle
      data-slot="resizable-handle"
      className={cn(
        "bg-border focus-visible:ring-ring relative flex w-px items-center justify-center after:absolute after:inset-y-0 after:left-1/2 after:w-1 after:-translate-x-1/2 focus-visible:ring-1 focus-visible:ring-offset-1 focus-visible:outline-hidden data-[panel-group-direction=vertical]:h-px data-[panel-group-direction=vertical]:w-full data-[panel-group-direction=vertical]:after:left-0 data-[panel-group-direction=vertical]:after:h-1 data-[panel-group-direction=vertical]:after:w-full data-[panel-group-direction=vertical]:after:translate-x-0 data-[panel-group-direction=vertical]:after:-translate-y-1/2 [&[data-panel-group-direction=vertical]>div]:rotate-90",
        className
      )}
      {...props}
    >
      {withHandle && (
        <div className="bg-border z-10 flex h-4 w-3 items-center justify-center rounded-xs border">
          <GripVerticalIcon className="size-2.5" />
        </div>
      )}
    </ResizablePrimitive.PanelResizeHandle>
  )
}

export { ResizablePanelGroup, ResizablePanel, ResizableHandle }

```

## HTTP 路由

### src/app/api/projects/route.ts

```tsx
import { auth } from "@clerk/nextjs/server";
import { createApiErrorResponse, createApiSuccessResponse } from "@/lib/api-response";
import { AppError, requireUserId } from "@/lib/app-error";
import { createProjectInputSchema } from "@/modules/projects/lib/schemas";
import { createProject, getProjects } from "@/modules/projects/server/service";

/**
 * 统一把 JSON 解析失败收口成业务层可识别的 `BAD_REQUEST`，
 * 避免直接把底层 `SyntaxError` 泄露给接口调用方。
 */
async function readJsonBody(request: Request) {
  try {
    return await request.json();
  } catch {
    throw new AppError({
      code: "BAD_REQUEST",
      message: "请求体不是有效的 JSON。",
    });
  }
}

/**
 * 返回当前登录用户的项目列表。
 * 鉴权在路由层完成，再把用户身份传给 service 层做数据过滤。
 */
export async function GET() {
  try {
    const { userId } = await auth();
    const projects = await getProjects({
      userId: requireUserId(userId),
    });

    return createApiSuccessResponse(projects);
  } catch (error) {
    return createApiErrorResponse(error);
  }
}

/**
 * 创建新项目，并立即为首条 prompt 建立消息与 taskRun。
 * 接口只返回项目实体；前端会在跳转到项目页后继续通过消息列表观察任务进度。
 */
export async function POST(request: Request) {
  try {
    const { userId } = await auth();
    const body = createProjectInputSchema.parse(await readJsonBody(request));
    const project = await createProject({
      ...body,
      userId: requireUserId(userId),
    });

    return createApiSuccessResponse(project, {
      status: 201,
    });
  } catch (error) {
    return createApiErrorResponse(error);
  }
}

```

### src/app/api/projects/[projectId]/route.ts

```tsx
import { auth } from "@clerk/nextjs/server";
import { createApiErrorResponse, createApiSuccessResponse } from "@/lib/api-response";
import { requireUserId } from "@/lib/app-error";
import { getProjectById } from "@/modules/projects/server/service";

interface RouteContext {
  params: Promise<{
    projectId: string;
  }>;
}

/**
 * 返回单个项目详情。
 * 这里不直接处理项目存在性或归属判断，而是统一交给 service 层收口为业务错误。
 */
export async function GET(_request: Request, context: RouteContext) {
  try {
    const { projectId } = await context.params;
    const { userId } = await auth();
    const project = await getProjectById({
      id: projectId,
      userId: requireUserId(userId),
    });

    return createApiSuccessResponse(project);
  } catch (error) {
    return createApiErrorResponse(error);
  }
}

```

### src/app/api/projects/[projectId]/messages/route.ts

```tsx
import { auth } from "@clerk/nextjs/server";
import { createApiErrorResponse, createApiSuccessResponse } from "@/lib/api-response";
import { AppError, requireUserId } from "@/lib/app-error";
import { createMessageBodySchema } from "@/modules/messages/lib/schemas";
import { createMessage, getMessages } from "@/modules/messages/server/service";

interface RouteContext {
  params: Promise<{
    projectId: string;
  }>;
}

/**
 * 统一把 JSON 解析失败收口成业务层错误，便于前端得到稳定的错误结构。
 */
async function readJsonBody(request: Request) {
  try {
    return await request.json();
  } catch {
    throw new AppError({
      code: "BAD_REQUEST",
      message: "请求体不是有效的 JSON。",
    });
  }
}

/**
 * 返回某个项目的完整消息时间线。
 * 具体的项目归属校验、超时任务清理和 fragment 快照补齐都由 service 层负责。
 */
export async function GET(_request: Request, context: RouteContext) {
  try {
    const { projectId } = await context.params;
    const { userId } = await auth();
    const messages = await getMessages({
      projectId,
      userId: requireUserId(userId),
    });

    return createApiSuccessResponse(messages);
  } catch (error) {
    return createApiErrorResponse(error);
  }
}

/**
 * 为当前项目创建一条新的用户消息并触发异步生成任务。
 * 请求体只接受消息正文；`projectId` 与 `userId` 由路由上下文补齐。
 */
export async function POST(request: Request, context: RouteContext) {
  try {
    const { projectId } = await context.params;
    const { userId } = await auth();
    const body = createMessageBodySchema.parse(await readJsonBody(request));
    const message = await createMessage({
      ...body,
      projectId,
      userId: requireUserId(userId),
    });

    return createApiSuccessResponse(message, {
      status: 201,
    });
  } catch (error) {
    return createApiErrorResponse(error);
  }
}

```

### src/app/api/inngest/route.ts

```tsx
import { serve } from "inngest/next";
import { inngest } from "@/inngest/client";
import { codeAgentFunciton } from "@/inngest/functions";

/**
 * Inngest 的 Next.js 路由入口。
 * Inngest 会通过这里接收事件投递、开发时的握手请求，以及实际的函数执行回调。
 */
export const { GET, POST, PUT } = serve({
  client: inngest,
  functions: [codeAgentFunciton],
});

```

## 数据层

### prisma/schema.prisma

```tsx
// This is your Prisma schema file,
// learn more about it in the docs: https://pris.ly/d/prisma-schema

// Looking for ways to speed up your queries, or scale easily with your serverless or edge functions?
// Try Prisma Accelerate: https://pris.ly/cli/accelerate-init

generator client {
  provider = "prisma-client-js"
  output   = "../src/generated/prisma"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

enum MessageRole {
  USER
  ASSISTANT
}

enum MessageType {
  RESULT
  ERROR
}

enum TaskRunStage {
  QUEUED
  SANDBOX
  GENERATING
  RETRYING
  FINALIZING
  COMPLETED
  FAILED
  TIMEOUT
}

enum TaskRunStatus {
  PENDING
  RUNNING
  SUCCEEDED
  FAILED
}

model Project {
  id   String @id @default(uuid())
  name String
  userId String

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
  lastActivityAt DateTime @default(now())

  messages Message[]
  taskRuns TaskRun[]
}

model Message {
  id        String      @id @default(uuid())
  content   String
  role      MessageRole
  type      MessageType
  createdAt DateTime    @default(now())
  updatedAt DateTime    @updatedAt

  fragment Fragment?
  requestTaskRun TaskRun? @relation("RequestMessageTaskRun")
  assistantTaskRun TaskRun? @relation("AssistantMessageTaskRun")

  projectId String
  project   Project @relation(fields: [projectId], references: [id], onDelete: Cascade)
}

model Fragment {
  id        String  @id @default(uuid())
  messageId String  @unique
  message   Message @relation(fields: [messageId], references: [id], onDelete: Cascade)

  sandboxUrl String
  sandboxId  String?
  title      String
  files      Json
  basedOnFragmentId String?
  basedOnFragment Fragment? @relation("FragmentLineage", fields: [basedOnFragmentId], references: [id], onDelete: SetNull)
  childFragments Fragment[] @relation("FragmentLineage")
  basedOnTaskRuns TaskRun[] @relation("BasedOnFragmentTaskRun")
  taskRunId String? @unique
  taskRun TaskRun? @relation(fields: [taskRunId], references: [id], onDelete: SetNull)

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model TaskRun {
  id String @id @default(uuid())

  projectId String
  project Project @relation(fields: [projectId], references: [id], onDelete: Cascade)

  requestMessageId String @unique
  requestMessage Message @relation("RequestMessageTaskRun", fields: [requestMessageId], references: [id], onDelete: Cascade)

  assistantMessageId String @unique
  assistantMessage Message @relation("AssistantMessageTaskRun", fields: [assistantMessageId], references: [id], onDelete: Cascade)

  basedOnFragmentId String?
  basedOnFragment Fragment? @relation("BasedOnFragmentTaskRun", fields: [basedOnFragmentId], references: [id], onDelete: SetNull)

  stage TaskRunStage @default(QUEUED)
  status TaskRunStatus @default(PENDING)
  attempt Int @default(1)
  sandboxId String?
  startedAt DateTime @default(now())
  finishedAt DateTime?
  errorCode String?
  errorMessage String?

  fragment Fragment?

  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}

model Usage {
  key    String    @id
  points Int
  expire DateTime?
}

```

### src/modules/projects/ui/workbench/store.ts

```tsx
"use client";

import { create } from "zustand";
import { persist } from "zustand/middleware";
import {
  type WorkbenchContentMode,
  type WorkbenchLayoutState,
  type WorkbenchViewMode,
} from "./types";

const DEFAULT_LAYOUT: WorkbenchLayoutState = {
  chat: 28,
  content: 72,
};
const DEFAULT_FILE_PANE_SIZE = 28;

interface WorkbenchScopeState {
  layout: WorkbenchLayoutState;
  filePaneSize: number;
  activeVersionId: string | null;
  comparisonVersionId: string | null;
  selectedFilePath: string | null;
  activeContentMode: WorkbenchContentMode;
  viewMode: WorkbenchViewMode;
  expandedFolders: string[];
}

interface WorkbenchStore {
  scopes: Record<string, WorkbenchScopeState>;
  ensureScope: (
    scopeId: string,
    defaults?: Partial<WorkbenchScopeState>
  ) => void;
  setLayout: (scopeId: string, layout: WorkbenchLayoutState) => void;
  setFilePaneSize: (scopeId: string, size: number) => void;
  setActiveVersion: (scopeId: string, versionId: string | null) => void;
  setComparisonVersion: (scopeId: string, versionId: string | null) => void;
  setSelectedFile: (scopeId: string, path: string | null) => void;
  setActiveContentMode: (
    scopeId: string,
    activeContentMode: WorkbenchContentMode
  ) => void;
  setViewMode: (scopeId: string, viewMode: WorkbenchViewMode) => void;
  toggleFolder: (scopeId: string, path: string) => void;
}

/**
 * 每个 workbench scope 的默认本地 UI 状态。
 * scope 通常对应某个项目页，刷新后会从持久化存储中恢复。
 */
function getDefaultScopeState(): WorkbenchScopeState {
  return {
    layout: DEFAULT_LAYOUT,
    filePaneSize: DEFAULT_FILE_PANE_SIZE,
    activeVersionId: null,
    comparisonVersionId: null,
    selectedFilePath: null,
    activeContentMode: "preview",
    viewMode: "code",
    expandedFolders: [],
  };
}

/**
 * 统一处理 scope 的“存在则更新，不存在则按默认值创建”逻辑，
 * 避免各个 action 都重复写初始化分支。
 */
function upsertScope(
  scopes: Record<string, WorkbenchScopeState>,
  scopeId: string,
  updater: (scope: WorkbenchScopeState) => WorkbenchScopeState
) {
  const currentScope = scopes[scopeId] ?? getDefaultScopeState();

  return {
    ...scopes,
    [scopeId]: updater(currentScope),
  };
}

/**
 * Workbench 的本地状态仓库。
 * 只持久化按 `scopeId` 分组的 UI 选择，不把服务端数据塞进 store，
 * 这样路由切换和刷新后能恢复工作台布局，同时仍以 React Query 为事实来源。
 */
export const useWorkbenchStore = create<WorkbenchStore>()(
  persist(
    (set) => ({
      scopes: {},
      // 首次进入某个 scope 时写入默认状态；已存在时保持用户上一次的本地选择。
      ensureScope: (scopeId, defaults) =>
        set((state) => ({
          scopes: state.scopes[scopeId]
            ? state.scopes
            : {
                ...state.scopes,
                [scopeId]: {
                  ...getDefaultScopeState(),
                  ...defaults,
                },
              },
        })),
      setLayout: (scopeId, layout) =>
        set((state) => ({
          scopes: upsertScope(state.scopes, scopeId, (scope) => ({
            ...scope,
            layout,
          })),
        })),
      setFilePaneSize: (scopeId, size) =>
        set((state) => ({
          scopes: upsertScope(state.scopes, scopeId, (scope) => ({
            ...scope,
            filePaneSize: size,
          })),
        })),
      setActiveVersion: (scopeId, versionId) =>
        set((state) => ({
          scopes: upsertScope(state.scopes, scopeId, (scope) => ({
            ...scope,
            activeVersionId: versionId,
          })),
        })),
      setComparisonVersion: (scopeId, versionId) =>
        set((state) => ({
          scopes: upsertScope(state.scopes, scopeId, (scope) => ({
            ...scope,
            comparisonVersionId: versionId,
          })),
        })),
      setSelectedFile: (scopeId, path) =>
        set((state) => ({
          scopes: upsertScope(state.scopes, scopeId, (scope) => ({
            ...scope,
            selectedFilePath: path,
          })),
        })),
      setActiveContentMode: (scopeId, activeContentMode) =>
        set((state) => ({
          scopes: upsertScope(state.scopes, scopeId, (scope) => ({
            ...scope,
            activeContentMode,
          })),
        })),
      setViewMode: (scopeId, viewMode) =>
        set((state) => ({
          scopes: upsertScope(state.scopes, scopeId, (scope) => ({
            ...scope,
            viewMode,
          })),
        })),
      toggleFolder: (scopeId, path) =>
        set((state) => ({
          scopes: upsertScope(state.scopes, scopeId, (scope) => ({
            ...scope,
            expandedFolders: scope.expandedFolders.includes(path)
              ? scope.expandedFolders.filter((folderPath) => folderPath !== path)
              : [...scope.expandedFolders, path],
          })),
        })),
    }),
    {
      name: "frontend-ai-workbench",
      // 只序列化纯状态字段，避免 action 函数进入持久化存储。
      partialize: (state) => ({
        scopes: state.scopes,
      }),
    }
  )
);

```



## 异步链路

### src/inngest/functions.ts

```tsx
import { inngest } from "./client";
import { appendFileSync } from "node:fs";
import { createRequire } from "node:module";
import {
  createAgent,
  createNetwork,
  createState,
  createTool,
  type Message,
  openai,
  type Tool,
} from "@inngest/agent-kit";
import { Sandbox } from "@e2b/code-interpreter";
import {
  getSandbox,
  lastAssistantTextMessageContent,
  parseAgentOutput,
} from "./utils";
import { FileCollection } from "@/types";
import {
  FRAGMENT_TITLE_PROMPT,
  PROMPT,
  RESPONSE_PROMPT,
} from "@/prompt";
import { z } from "zod";
import { type Prisma } from "@/generated/prisma";
import prisma from "@/lib/db";
import { AGENT_RUN_TIMEOUT_IN_MS, SANDBOX_TIMEOUT_IN_MS } from "@/constants";
import { getTaskRunText } from "@/lib/task-run-text";
import { isPrismaTransactionStartTimeoutError } from "@/lib/database-error";
import { APP_SLUG } from "@/lib/branding";
import {
  ensureClientDirective,
  normalizeGeneratedFiles,
} from "@/inngest/file-safety";
import { collectProjectSnapshotFromSandbox } from "@/inngest/project-snapshot";
import {
  buildRetryInstruction,
  getRetryingTextKey,
  hasPreviewEntryChanged,
  PREVIEW_ENTRY_PATHS,
  resolveTaskSummary,
} from "@/inngest/generation-helpers";
import { runPrismaOperationsSequentially } from "@/modules/projects/server/task-run-helpers";

const require = createRequire(import.meta.url);

interface AgentState {
  summary: string;
  files: FileCollection;
  hasFileChanges: boolean;
}

interface TaskRunContext {
  id: string;
  basedOnFragmentId: string | null;
}

interface AssistantTaskRunUpdate {
  content: string;
  type?: "RESULT" | "ERROR";
  stage?: "QUEUED" | "SANDBOX" | "GENERATING" | "RETRYING" | "FINALIZING" | "COMPLETED" | "FAILED" | "TIMEOUT";
  status?: "PENDING" | "RUNNING" | "SUCCEEDED" | "FAILED";
  attempt?: number;
  sandboxId?: string | null;
  errorCode?: string | null;
  errorMessage?: string | null;
  finishedAt?: Date | null;
}

interface AgentRunSnapshot {
  summary: string;
  files: FileCollection;
  hasFileChanges: boolean;
  lastAssistantText?: string;
}

interface TaskLogContext {
  projectId: string;
  assistantMessageId: string | null;
  taskRunId: string | null;
}

const TASK_LOG_FILE_PATH =
  process.env.CODE_AGENT_LOG_FILE ?? `/tmp/${APP_SLUG}-agent.log`;
const RETRYABLE_AGENT_RUN_ERROR_PATTERNS = [
  /Failed to parse JSON with backticks/i,
  /Unexpected end of JSON input/i,
  /Unexpected token .* in JSON/i,
  /Expected ',' or '}' after property value in JSON/i,
  /Unterminated string in JSON/i,
];
const MAX_RETRYABLE_AGENT_RUN_ATTEMPTS = 2;

/**
 * 为单次任务执行构造统一日志上下文。
 * 后续所有 step/tool/model 日志都会带上这些字段，便于排查同一条任务链路。
 */
function createTaskLogContext(params: {
  projectId: string;
  assistantMessageId?: string;
  taskRunId?: string | null;
}): TaskLogContext {
  return {
    projectId: params.projectId,
    assistantMessageId: params.assistantMessageId ?? null,
    taskRunId: params.taskRunId ?? null,
  };
}

/**
 * 追加写入本地任务日志文件。
 * 这是调试辅助能力，失败时必须静默，不能影响主流程。
 */
function writeTaskLogEntry(entry: Record<string, unknown>) {
  try {
    appendFileSync(
      TASK_LOG_FILE_PATH,
      `${JSON.stringify({
        pid: process.pid,
        ...entry,
      })}\n`
    );
  } catch {
    // 忽略调试日志写入失败，避免影响主流程
  }
}

function serializeTaskError(error: unknown) {
  if (error instanceof Error) {
    return {
      name: error.name,
      message: error.message,
      stack: error.stack,
    };
  }

  return {
    message: String(error),
  };
}

function getErrorMessage(error: unknown) {
  return error instanceof Error ? error.message : String(error);
}

function isRetryableAgentRunError(error: unknown) {
  const message = getErrorMessage(error);
  return RETRYABLE_AGENT_RUN_ERROR_PATTERNS.some((pattern) =>
    pattern.test(message)
  );
}

function logTaskEvent(
  event: string,
  context: TaskLogContext,
  details: Record<string, unknown> = {}
) {
  const payload = {
    timestamp: new Date().toISOString(),
    event,
    ...context,
    ...details,
  };

  console.info("[code-agent]", payload);
  writeTaskLogEntry({
    level: "info",
    ...payload,
  });
}

/**
 * 给异步步骤包一层结构化日志，统一记录开始、成功、失败和耗时。
 */
async function withTaskLog<T>(
  context: TaskLogContext,
  event: string,
  fn: () => Promise<T>,
  details: Record<string, unknown> = {}
) {
  const startedAt = Date.now();
  logTaskEvent(`${event}.start`, context, details);

  try {
    const result = await fn();

    logTaskEvent(`${event}.success`, context, {
      ...details,
      durationMs: Date.now() - startedAt,
    });

    return result;
  } catch (error) {
    const payload = {
      timestamp: new Date().toISOString(),
      event: `${event}.error`,
      ...context,
      ...details,
      durationMs: Date.now() - startedAt,
      error: serializeTaskError(error),
    };

    console.error("[code-agent]", payload);
    writeTaskLogEntry({
      level: "error",
      ...payload,
    });

    throw error;
  }
}

/**
 * 进程级异常日志安装器。
 * 只会安装一次，用于兜底记录 Inngest worker 中未被显式捕获的异常。
 */
function installProcessTaskLogHandlers() {
  const globalForTaskLogging = globalThis as typeof globalThis & {
    codeAgentProcessLogHandlersInstalled?: boolean;
  };

  if (globalForTaskLogging.codeAgentProcessLogHandlersInstalled) {
    return;
  }

  process.on("unhandledRejection", (reason) => {
    writeTaskLogEntry({
      level: "fatal",
      timestamp: new Date().toISOString(),
      event: "process.unhandledRejection",
      error: serializeTaskError(reason),
    });
  });

  process.on("uncaughtException", (error) => {
    writeTaskLogEntry({
      level: "fatal",
      timestamp: new Date().toISOString(),
      event: "process.uncaughtException",
      error: serializeTaskError(error),
    });
  });

  globalForTaskLogging.codeAgentProcessLogHandlersInstalled = true;
}

/**
 * 拦截全局 fetch，专门给 DashScope 模型请求补调试日志。
 * 这里不会修改业务返回值，只是记录请求耗时、finish reason 和 tool call JSON 质量。
 */
function installFetchTaskLogInterceptor() {
  const globalForTaskLogging = globalThis as typeof globalThis & {
    codeAgentFetchLogInstalled?: boolean;
    codeAgentOriginalFetch?: typeof fetch;
  };

  if (globalForTaskLogging.codeAgentFetchLogInstalled) {
    return;
  }

  const originalFetch = globalThis.fetch.bind(globalThis);
  globalForTaskLogging.codeAgentOriginalFetch = originalFetch;

  globalThis.fetch = async (input, init) => {
    const startedAt = Date.now();
    const requestUrl =
      typeof input === "string"
        ? input
        : input instanceof URL
          ? input.toString()
          : input.url;
    const method =
      init?.method ??
      (typeof input === "string" || input instanceof URL ? "GET" : input.method);
    const isDashScopeChatRequest =
      requestUrl.includes("dashscope.aliyuncs.com") &&
      requestUrl.includes("/chat/completions");

    if (isDashScopeChatRequest) {
      writeTaskLogEntry({
        level: "info",
        timestamp: new Date().toISOString(),
        event: "model.fetch.start",
        method,
        requestUrl,
      });
    }

    try {
      const response = await originalFetch(input, init);

      if (isDashScopeChatRequest) {
        const responseText = await response.clone().text();
        let details: Record<string, unknown> = {
          status: response.status,
          ok: response.ok,
          durationMs: Date.now() - startedAt,
        };

        try {
          const payload = JSON.parse(responseText);
          const choice = payload.choices?.[0];
          const toolCalls = Array.isArray(choice?.message?.tool_calls)
            ? choice.message.tool_calls
            : [];
          const toolArgumentDiagnostics = toolCalls.map(
            (tool: {
              function?: {
                name?: string;
                arguments?: string;
              };
            }) => {
              const args = tool.function?.arguments;

              if (typeof args !== "string") {
                return {
                  name: tool.function?.name ?? null,
                  argumentsState: "missing",
                };
              }

              try {
                JSON.parse(args);
                return {
                  name: tool.function?.name ?? null,
                  argumentsState: "valid-json",
                  argumentsLength: args.length,
                };
              } catch (error) {
                return {
                  name: tool.function?.name ?? null,
                  argumentsState: "invalid-json",
                  argumentsLength: args.length,
                  parseError: serializeTaskError(error),
                  argumentsPreview: args.slice(0, 500),
                };
              }
            }
          );

          details = {
            ...details,
            finishReason: choice?.finish_reason ?? choice?.finishReason ?? null,
            contentPreview:
              typeof choice?.message?.content === "string"
                ? choice.message.content.slice(0, 300)
                : null,
            toolCalls: toolArgumentDiagnostics,
          };
        } catch (error) {
          details = {
            ...details,
            parseState: "invalid-response-json",
            responsePreview: responseText.slice(0, 1000),
            parseError: serializeTaskError(error),
          };
        }

        writeTaskLogEntry({
          level: response.ok ? "info" : "error",
          timestamp: new Date().toISOString(),
          event: "model.fetch.complete",
          ...details,
        });
      }

      return response;
    } catch (error) {
      if (isDashScopeChatRequest) {
        writeTaskLogEntry({
          level: "error",
          timestamp: new Date().toISOString(),
          event: "model.fetch.error",
          method,
          requestUrl,
          durationMs: Date.now() - startedAt,
          error: serializeTaskError(error),
        });
      }

      throw error;
    }
  };

  globalForTaskLogging.codeAgentFetchLogInstalled = true;
}

installProcessTaskLogHandlers();
installFetchTaskLogInterceptor();

/**
 * 构造接入 DashScope 兼容层的模型实例，并在模型调用前补充一条摘要日志。
 */
function createDashScopeModel(modelLabel: string) {
  const model = openai({
    model: "qwen-plus",
    apiKey: process.env.DASHSCOPE_API_KEY,
    baseUrl: "https://dashscope.aliyuncs.com/compatible-mode/v1",
  });
  const originalOnCall = model.onCall as
    | ((modelPayload: unknown, body: unknown) => void)
    | undefined;

  return Object.assign(model, {
    onCall(modelPayload: {
      model?: string;
      url?: string;
      format?: string;
    }, body: {
      messages?: Array<{ role?: string; content?: unknown }>;
      tools?: unknown[];
    }) {
      originalOnCall?.(modelPayload, body);

      const messages = Array.isArray((body as { messages?: unknown[] }).messages)
        ? (body as { messages: Array<{ role?: string; content?: unknown }> }).messages
        : [];
      const lastMessage = messages.at(-1);
      const toolDefinitions = Array.isArray((body as { tools?: unknown[] }).tools)
        ? (body as { tools: unknown[] }).tools
        : [];

      writeTaskLogEntry({
        level: "info",
        timestamp: new Date().toISOString(),
        event: "model.call.prepare",
        modelLabel,
        model: modelPayload.model,
        url: modelPayload.url,
        format: modelPayload.format,
        messageCount: messages.length,
        toolDefinitionCount: toolDefinitions.length,
        lastMessageRole: lastMessage?.role ?? null,
        lastMessagePreview:
          typeof lastMessage?.content === "string"
            ? lastMessage.content.slice(0, 300)
            : null,
      });
    },
  });
}

/**
 * 在脱离 Inngest AsyncLocalStorage 的上下文里运行异步模型调用。
 * 这是为了避免某些长链路 agent 运行时和 Inngest 内部上下文产生耦合问题。
 */
async function runOutsideInngestAsyncContext<T>(fn: () => Promise<T>) {
  const { getAsyncLocalStorage } = require(
    "inngest/components/execution/als"
  ) as {
    getAsyncLocalStorage: () => Promise<{
      run<TResult>(store: unknown, callback: () => TResult): TResult;
    }>;
  };
  const asyncLocalStorage = (await getAsyncLocalStorage()) as {
    run<TResult>(store: unknown, callback: () => TResult): TResult;
  };

  return await asyncLocalStorage.run(undefined, fn);
}

/**
 * 统一回写 assistant 消息、项目活跃时间和 taskRun 状态。
 * 任务进入不同阶段时都会走这里，保证前端轮询看到的三份数据同步推进。
 */
async function updateAssistantTaskRun(
  assistantMessageId: string | undefined,
  update: AssistantTaskRunUpdate
) {
  if (!assistantMessageId) {
    return;
  }

  const now = update.finishedAt ?? new Date();

  const updatedMessage = await prisma.message.update({
    where: {
      id: assistantMessageId,
    },
    data: {
      content: update.content,
      type: update.type ?? "RESULT",
    },
    select: {
      projectId: true,
    },
  });

  await prisma.project.update({
    where: {
      id: updatedMessage.projectId,
    },
    data: {
      lastActivityAt: now,
    },
  });

  await prisma.taskRun.updateMany({
    where: {
      assistantMessageId,
    },
    data: {
      ...(update.stage ? { stage: update.stage } : {}),
      ...(update.status ? { status: update.status } : {}),
      ...(typeof update.attempt === "number" ? { attempt: update.attempt } : {}),
      ...(update.sandboxId !== undefined ? { sandboxId: update.sandboxId } : {}),
      ...(update.errorCode !== undefined ? { errorCode: update.errorCode } : {}),
      ...(update.errorMessage !== undefined
        ? { errorMessage: update.errorMessage }
        : {}),
      ...(update.finishedAt !== undefined ? { finishedAt: update.finishedAt } : {}),
    },
  });
}

/**
 * 给任意异步任务加超时保护。
 * 超时后会抛出调用方提供的固定消息，便于外层按统一语义识别 `TIMEOUT`。
 */
async function runWithTimeout<T>(
  task: Promise<T>,
  timeoutInMs: number,
  timeoutMessage: string
) {
  let timeoutId: NodeJS.Timeout | undefined;

  try {
    return await Promise.race([
      task,
      new Promise<T>((_, reject) => {
        timeoutId = setTimeout(() => {
          reject(new Error(timeoutMessage));
        }, timeoutInMs);
      }),
    ]);
  } finally {
    if (timeoutId) {
      clearTimeout(timeoutId);
    }
  }
}

function normalizeFileCollection(value: unknown): FileCollection {
  if (!value || typeof value !== "object" || Array.isArray(value)) {
    return {};
  }

  const entries = Object.entries(value).filter((entry): entry is [string, string] => {
    const [, content] = entry;
    return typeof content === "string";
  });

  return normalizeGeneratedFiles(Object.fromEntries(entries));
}

function truncateContent(content: string, maxLength: number) {
  if (content.length <= maxLength) {
    return content;
  }

  return `${content.slice(0, maxLength)}\n...truncated...`;
}

function getProjectContextEntries(files: FileCollection) {
  return Object.entries(files)
    .sort(([pathA], [pathB]) => {
      const score = (path: string) => {
        if (path === "app/page.tsx") {
          return 0;
        }

        if (path.startsWith("app/")) {
          return 1;
        }

        if (path.endsWith(".tsx")) {
          return 2;
        }

        return 3;
      };

      return score(pathA) - score(pathB) || pathA.localeCompare(pathB);
    })
    .slice(0, 8);
}

/**
 * 把已有项目文件摘要注入到 agent 对话里。
 * 这一步只摘取少量高相关文件，避免追改场景把整个项目上下文一股脑塞给模型。
 */
function buildProjectContextMessage(
  files: FileCollection
): Message | undefined {
  const contextEntries = getProjectContextEntries(files);

  if (contextEntries.length === 0) {
    return undefined;
  }

  const fileList = contextEntries.map(([path]) => `- ${path}`).join("\n");
  const fileContents = contextEntries
    .map(
      ([path, content]) =>
        `<file path="${path}">\n${truncateContent(content, 4000)}\n</file>`
    )
    .join("\n\n");

  const content = `这是一次针对现有项目的追改。最新生成的文件已经恢复到沙箱中。\n你必须在现有实现上直接修改，而不是从头重建。\n如果不确定从哪里开始，请先检查 app/page.tsx。\n\n当前项目文件：\n${fileList}\n\n相关文件内容：\n${fileContents}`;

  return {
    type: "text",
    role: "user",
    content,
  };
}

/**
 * 从 sandbox 反查本轮可能写过的文件。
 * 当 agent 工具状态没正确回填时，这里可以作为兜底，确认是否其实已经产生了文件修改。
 */
async function recoverFilesFromSandbox(
  sandboxId: string,
  comparisonFiles: FileCollection,
  currentFiles: FileCollection
) {
  const sandbox = await getSandbox(sandboxId);
  const candidatePaths = new Set([
    ...Object.keys(comparisonFiles),
    ...Object.keys(currentFiles),
  ]);

  if (candidatePaths.size === 0) {
    for (const path of PREVIEW_ENTRY_PATHS) {
      candidatePaths.add(path);
    }
  }

  const recoveredFiles = { ...currentFiles };
  let hasRecoveredChanges = false;

  for (const path of candidatePaths) {
    try {
      const content = ensureClientDirective(path, await sandbox.files.read(path));
      recoveredFiles[path] = content;

      if (comparisonFiles[path] !== content) {
        hasRecoveredChanges = true;
      }
    } catch {
      continue;
    }
  }

  return {
    files: recoveredFiles,
    hasRecoveredChanges,
  };
}

/**
 * 核心代码生成工作流。
 * 事件上游来自项目创建/消息创建时投递的 `code-agent/run`；
 * 下游会持续回写 assistant 消息、taskRun、fragment 和项目活跃时间。
 */
export const codeAgentFunciton = inngest.createFunction(
  { id: "code-agent" },
  { event: "code-agent/run" },
  async ({ event, step }) => {
    const assistantMessageId = event.data.assistantMessageId as
      | string
      | undefined;
    let taskLogContext = createTaskLogContext({
      projectId: String(event.data.projectId),
      assistantMessageId,
    });

    try {
      logTaskEvent("function.start", taskLogContext);

      const taskRunContext = await step.run("get-task-run-context", async () => {
        if (!assistantMessageId) {
          return null;
        }

        const taskRun = await prisma.taskRun.findUnique({
          where: {
            assistantMessageId,
          },
          select: {
            id: true,
            basedOnFragmentId: true,
          },
        });

        return taskRun satisfies TaskRunContext | null;
      });

      taskLogContext = createTaskLogContext({
        projectId: String(event.data.projectId),
        assistantMessageId,
        taskRunId: taskRunContext?.id ?? null,
      });

      logTaskEvent("task-run-context.loaded", taskLogContext, {
        basedOnFragmentId: taskRunContext?.basedOnFragmentId ?? null,
      });

      await step.run("mark-task-queued", async () => {
        await updateAssistantTaskRun(assistantMessageId, {
          content: getTaskRunText("queued"),
          stage: "QUEUED",
          status: "PENDING",
          errorCode: null,
          errorMessage: null,
          finishedAt: null,
        });
      });

      // 每次运行都分配独立 sandbox；后续恢复旧版本文件、工具执行和预览都依赖这个沙箱。
      const sandboxId = await step.run("get-sandbox-id", async () => {
        return withTaskLog(taskLogContext, "sandbox.create", async () => {
          const sandbox = await Sandbox.create("ai-nextjs-test-2");
          await sandbox.setTimeout(SANDBOX_TIMEOUT_IN_MS);
          return sandbox.sandboxId;
        });
      });

      const latestFragmentFiles = await step.run(
        "get-base-fragment-files",
        async () => {
          if (taskRunContext?.basedOnFragmentId) {
            const basedOnFragment = await prisma.fragment.findUnique({
              where: {
                id: taskRunContext.basedOnFragmentId,
              },
              select: {
                files: true,
              },
            });

            return normalizeFileCollection(basedOnFragment?.files);
          }

          const latestFragment = await prisma.fragment.findFirst({
            where: {
              message: {
                projectId: event.data.projectId,
              },
            },
            orderBy: {
              createdAt: "desc",
            },
            select: {
              files: true,
            },
          });

          return normalizeFileCollection(latestFragment?.files);
        }
      );

      // 如果是空白项目，先记录 sandbox 里初始入口文件，供后续判断本轮是否真的生成了可预览页面。
      const initialPreviewEntryFiles = await step.run(
        "get-initial-preview-entry-files",
        async () => {
          const sandbox = await getSandbox(sandboxId);
          const files: FileCollection = {};

          for (const path of PREVIEW_ENTRY_PATHS) {
            try {
              files[path] = ensureClientDirective(
                path,
                await sandbox.files.read(path)
              );
            } catch {
              continue;
            }
          }

          return files;
        }
      );

      await step.run("mark-sandbox-ready", async () => {
        await updateAssistantTaskRun(assistantMessageId, {
          content: getTaskRunText("sandbox"),
          stage: "SANDBOX",
          status: "RUNNING",
          sandboxId,
        });
      });

      await step.run("restore-latest-fragment-files", async () => {
        if (Object.keys(latestFragmentFiles).length === 0) {
          return;
        }

        const sandbox = await getSandbox(sandboxId);

        for (const [path, content] of Object.entries(latestFragmentFiles)) {
          await sandbox.files.write(path, content);
        }
      });

      const previousMessages = (await step.run(
        "get-previous-messages",
        async () => {
          const formattedMessages: Message[] = [];

          const messages = await prisma.message.findMany({
            where: {
              projectId: event.data.projectId,
            },
            orderBy: {
              createdAt: "desc",
            },
            take: 6,
          });

          for (const message of messages) {
            if (message.id === assistantMessageId) {
              continue;
            }

            formattedMessages.push({
              type: "text",
              role: message.role === "ASSISTANT" ? "assistant" : "user",
              content: message.content,
            });
          }

          return formattedMessages.reverse();
        }
      )) as Message[];

      // 追改场景会把上一个版本的关键文件内容一并喂给模型，提醒它在现有实现上原地修改。
      const projectContextMessage = buildProjectContextMessage(
        latestFragmentFiles
      );

      const baseMessages: Message[] = projectContextMessage
        ? [...previousMessages, projectContextMessage]
        : previousMessages;
      const hasExistingFiles = Object.keys(latestFragmentFiles).length > 0;
      const previewComparisonFiles = hasExistingFiles
        ? latestFragmentFiles
        : initialPreviewEntryFiles;

      const createAgentState = (messages: Message[]) =>
        createState<AgentState>(
          {
            summary: "",
            files: { ...latestFragmentFiles },
            hasFileChanges: false,
          },
          {
            messages,
          }
        );

      // 生成过程允许针对“工具调用 JSON 解析失败”这类可恢复错误自动重试少量次数。
      const runGenerationPass = async (
        stepId: string,
        input: string,
        messages: Message[]
      ) => {
        let lastError: unknown;

        for (
          let attempt = 1;
          attempt <= MAX_RETRYABLE_AGENT_RUN_ATTEMPTS;
          attempt += 1
        ) {
          const attemptStepId =
            attempt === 1 ? stepId : `${stepId}-retry-${attempt - 1}`;
          const state = createAgentState(messages);

          try {
            return await step.run(attemptStepId, async () =>
              withTaskLog(
                taskLogContext,
                attemptStepId,
                async () => {
                  const result = await runWithTimeout(
                    runOutsideInngestAsyncContext(() =>
                      network.run(input, { state })
                    ),
                    AGENT_RUN_TIMEOUT_IN_MS,
                    getTaskRunText("timeout")
                  );

                  return {
                    summary: result.state.data.summary,
                    files: result.state.data.files,
                    hasFileChanges: result.state.data.hasFileChanges,
                    lastAssistantText: lastAssistantTextMessageContent(
                      result.state.results.at(-1)
                    ),
                  } satisfies AgentRunSnapshot;
                },
                {
                  attempt,
                  inputLength: input.length,
                }
              )
            );
          } catch (error) {
            lastError = error;

            if (
              !isRetryableAgentRunError(error) ||
              attempt >= MAX_RETRYABLE_AGENT_RUN_ATTEMPTS
            ) {
              throw error;
            }

            logTaskEvent(`${stepId}.retrying`, taskLogContext, {
              attempt,
              nextAttempt: attempt + 1,
              reason: getErrorMessage(error),
            });
          }
        }

        throw lastError instanceof Error ? lastError : new Error(String(lastError));
      };

      // 主代理只负责代码生成与文件读写；标题和最终回复会在后处理阶段单独生成。
      const codeAgent = createAgent<AgentState>({
        name: "code-agent",
        description: "An expert coding agent",
        system: PROMPT,
        model: createDashScopeModel("code-agent"),
        tools: [
          createTool({
            name: "terminal",
            description: "Use the terminal to run commands",
            parameters: z.object({
              command: z.string(),
            }),
            handler: async ({ command }) => {
              return await withTaskLog(
                taskLogContext,
                "tool.terminal",
                async () => {
                  const buffers = {
                    stdout: "",
                    stderr: "",
                  };

                  try {
                    const sandbox = await getSandbox(sandboxId);
                    const result = await sandbox.commands.run(command, {
                      onStdout: (data: string) => {
                        buffers.stdout += data;
                      },
                      onStderr: (data: string) => {
                        buffers.stderr += data;
                      },
                    });

                    return result.stdout;
                  } catch (error) {
                    console.error(
                      `command failed: ${error}\nstdOut: ${buffers.stdout}\nstdError: ${buffers.stderr}`
                    );
                    return `command failed: ${error}\nstdOut: ${buffers.stdout}\nstdError: ${buffers.stderr}`;
                  }
                },
                {
                  command,
                }
              );
            },
          }),
          createTool({
            name: "createOrUpdateFiles",
            description: "Create or update files in the sandbox",
            parameters: z.object({
              files: z.array(
                z.object({
                  path: z.string(),
                  content: z.string(),
                })
              ),
            }),
            handler: async (
              { files },
              { network }: Tool.Options<AgentState>
            ) => {
              const newFiles = await withTaskLog(
                taskLogContext,
                "tool.createOrUpdateFiles",
                async () => {
                  try {
                    const updatedFiles = network.state.data.files || {};
                    const sandbox = await getSandbox(sandboxId);

                    for (const file of files) {
                      const safeContent = ensureClientDirective(
                        file.path,
                        file.content
                      );

                      await sandbox.files.write(file.path, safeContent);
                      updatedFiles[file.path] = safeContent;
                    }

                    return updatedFiles;
                  } catch (error) {
                    return "Error: " + error;
                  }
                },
                {
                  fileCount: files.length,
                  paths: files.map((file) => file.path),
                }
              );

              if (typeof newFiles === "object") {
                network.state.data.files = newFiles;
                network.state.data.hasFileChanges = true;
              }
            },
          }),
          createTool({
            name: "readFiles",
            description: "Read files from the sandbox",
            parameters: z.object({
              files: z.array(z.string()),
            }),
            handler: async ({ files }) => {
              return await withTaskLog(
                taskLogContext,
                "tool.readFiles",
                async () => {
                  try {
                    const sandbox = await getSandbox(sandboxId);
                    const contents = [];

                    for (const file of files) {
                      const content = await sandbox.files.read(file);
                      contents.push({ path: file, content });
                    }

                    return JSON.stringify(contents);
                  } catch (error) {
                    return "Error: " + error;
                  }
                },
                {
                  fileCount: files.length,
                  paths: files,
                }
              );
            },
          }),
        ],
        lifecycle: {
          onResponse: async ({ result, network }) => {
            const lastAssistantTextMessageText =
              lastAssistantTextMessageContent(result);

            logTaskEvent("agent.response", taskLogContext, {
              textPreview: lastAssistantTextMessageText?.slice(0, 300) ?? null,
              hasSummary: Boolean(
                lastAssistantTextMessageText?.includes("<task_summary>")
              ),
            });

            if (lastAssistantTextMessageText && network) {
              if (lastAssistantTextMessageText.includes("<task_summary>")) {
                network.state.data.summary = lastAssistantTextMessageText;
              }
            }

            return result;
          },
        },
      });

      const network = createNetwork<AgentState>({
        name: "coding-agent-network",
        agents: [codeAgent],
        maxIter: 15,
        defaultState: createAgentState(baseMessages),
        router: async ({ network }) => {
          const summary = network.state.data.summary;

          if (summary) {
            return;
          }

          return codeAgent;
        },
      });

      await step.run("mark-generating", async () => {
        await updateAssistantTaskRun(assistantMessageId, {
          content: getTaskRunText("generating"),
          stage: "GENERATING",
          status: "RUNNING",
        });
      });

      let result = await runGenerationPass(
        "run-code-agent-first-pass",
        event.data.value,
        baseMessages
      );

      // 工具状态没有声明改动时，再回源 sandbox 检查一次，避免漏掉真实已写入的文件。
      if (!result.hasFileChanges) {
        const recoveredFiles = await step.run(
          "recover-first-run-file-writes",
          async () =>
            recoverFilesFromSandbox(
              sandboxId,
              previewComparisonFiles,
              result.files
            )
        );

        if (recoveredFiles.hasRecoveredChanges) {
          result.files = recoveredFiles.files;
          result.hasFileChanges = true;
        }
      }

      const hasFreshPreviewEntryChange =
        hasExistingFiles ||
        hasPreviewEntryChanged(
          initialPreviewEntryFiles,
          result.files
        );

      // 若首轮没有实际文件改动，或没有形成新的可渲染预览入口，则补一轮强约束重试。
      if (!result.hasFileChanges || !hasFreshPreviewEntryChange) {
        await step.run("mark-retrying", async () => {
          await updateAssistantTaskRun(assistantMessageId, {
            content: getTaskRunText(getRetryingTextKey(hasExistingFiles)),
            stage: "RETRYING",
            status: "RUNNING",
            attempt: 2,
          });
        });

        const retryMessages: Message[] = [
          ...baseMessages,
          {
            type: "text",
            role: "user",
            content: buildRetryInstruction(event.data.value, hasExistingFiles),
          },
        ];

        result = await runGenerationPass(
          "run-code-agent-retry-pass",
          event.data.value,
          retryMessages
        );

        if (!result.hasFileChanges) {
          const recoveredFiles = await step.run(
            "recover-retry-run-file-writes",
            async () =>
              recoverFilesFromSandbox(
                sandboxId,
                previewComparisonFiles,
                result.files
              )
          );

          if (recoveredFiles.hasRecoveredChanges) {
            result.files = recoveredFiles.files;
            result.hasFileChanges = true;
          }
        }
      }

      await step.run("mark-finalizing", async () => {
        await updateAssistantTaskRun(assistantMessageId, {
          content: getTaskRunText("finalizing"),
          stage: "FINALIZING",
          status: "RUNNING",
        });
      });

      result.summary = resolveTaskSummary({
        currentSummary: result.summary,
        assistantText: result.lastAssistantText,
        request: event.data.value,
      });

      const hasRenderablePreview =
        hasExistingFiles ||
        hasPreviewEntryChanged(
          initialPreviewEntryFiles,
          result.files
        );

      const isError =
        !result.hasFileChanges || !hasRenderablePreview;

      if (isError) {
        // 运行结束但没有产出有效文件或预览时，统一按“空结果”失败态回写给前端。
        await step.run("save-empty-result", async () => {
          await updateAssistantTaskRun(assistantMessageId, {
            content: getTaskRunText("empty"),
            type: "ERROR",
            stage: "FAILED",
            status: "FAILED",
            errorCode: "EMPTY_RESULT",
            errorMessage: getTaskRunText("empty"),
            finishedAt: new Date(),
          });
        });

        return {
          title: "Fragment",
          files: result.files,
          summary: result.summary,
        };
      }

      // 代码生成成功后，再用更轻量的模型把任务摘要转成版本标题和用户可读回复。
      const fragmentTitleGenerator = createAgent({
        name: "fragment-title-generator",
        description: "A fragment title generator",
        system: FRAGMENT_TITLE_PROMPT,
        model: createDashScopeModel("fragment-title-generator"),
      });

      const responseGenerator = createAgent({
        name: "response-generator",
        description: "A response generator",
        system: RESPONSE_PROMPT,
        model: createDashScopeModel("response-generator"),
      });

      const fragmentTitle = await step.run(
        "generate-fragment-title",
        async () =>
          withTaskLog(
            taskLogContext,
            "generate-fragment-title",
            async () => {
              const { output } = await runWithTimeout(
                runOutsideInngestAsyncContext(() =>
                  fragmentTitleGenerator.run(result.summary)
                ),
                AGENT_RUN_TIMEOUT_IN_MS,
                getTaskRunText("timeout")
              );

              return parseAgentOutput(output);
            },
            {
              summaryLength: result.summary.length,
            }
          )
      );

      const responseContent = await step.run("generate-response", async () =>
        withTaskLog(
          taskLogContext,
            "generate-response",
            async () => {
              const { output } = await runWithTimeout(
                runOutsideInngestAsyncContext(() =>
                  responseGenerator.run(result.summary)
                ),
                AGENT_RUN_TIMEOUT_IN_MS,
                getTaskRunText("timeout")
              );

            return parseAgentOutput(output);
          },
          {
            summaryLength: result.summary.length,
          }
        )
      );

      const sandboxUrl = await step.run("get-sandbox-url", async () => {
        const sandbox = await getSandbox(sandboxId);
        const host = sandbox.getHost(3000);
        return `https://${host}`;
      });

      const incrementalFiles = result.files;
      result.files = await step.run("collect-project-snapshot", async () => {
        try {
          return await withTaskLog(
            taskLogContext,
            "collect-project-snapshot",
            async () =>
              collectProjectSnapshotFromSandbox(sandboxId, incrementalFiles),
            {
              seedFileCount: Object.keys(incrementalFiles).length,
            }
          );
        } catch (error) {
          logTaskEvent("collect-project-snapshot.fallback", taskLogContext, {
            seedFileCount: Object.keys(incrementalFiles).length,
            reason: getErrorMessage(error),
          });

          return incrementalFiles;
        }
      });

      // 最终落库会同时更新 assistant 消息、fragment、taskRun 和项目活跃时间；
      // 若事务拿不到启动窗口，则退化成顺序执行，保持与消息创建链路一致。
      await step.run("save-result", async () =>
        withTaskLog(
          taskLogContext,
          "save-result",
          async () => {
            const finishedAt = new Date();

            if (!assistantMessageId) {
              const createdMessage = await prisma.message.create({
                data: {
                  projectId: event.data.projectId,
                  content: responseContent,
                  role: "ASSISTANT",
                  type: "RESULT",
                },
              });

              await prisma.fragment.create({
                data: {
                  messageId: createdMessage.id,
                  sandboxUrl,
                  sandboxId,
                  title: fragmentTitle,
                  files: result.files,
                  basedOnFragmentId: taskRunContext?.basedOnFragmentId ?? null,
                  taskRunId: taskRunContext?.id ?? null,
                },
              });
                
              await prisma.project.update({
                where: {
                  id: event.data.projectId,
                },
                data: {
                  lastActivityAt: finishedAt,
                },
              });

              if (taskRunContext?.id) {
                await prisma.taskRun.update({
                  where: {
                    id: taskRunContext.id,
                  },
                  data: {
                    stage: "COMPLETED",
                    status: "SUCCEEDED",
                    finishedAt,
                  },
                });
              }

              return createdMessage;
            }

            const updateAssistantMessageOperation = prisma.message.update({
              where: {
                id: assistantMessageId,
              },
              data: {
                content: responseContent,
                type: "RESULT",
              },
            });

            const operations: Prisma.PrismaPromise<unknown>[] = [
              updateAssistantMessageOperation,
              prisma.fragment.create({
                data: {
                  messageId: assistantMessageId,
                  sandboxUrl,
                  sandboxId,
                  title: fragmentTitle,
                  files: result.files,
                  basedOnFragmentId: taskRunContext?.basedOnFragmentId ?? null,
                  taskRunId: taskRunContext?.id ?? null,
                },
              }),
              prisma.project.update({
                where: {
                  id: event.data.projectId,
                },
                data: {
                  lastActivityAt: finishedAt,
                },
              }),
            ];

            if (taskRunContext?.id) {
              operations.push(
                prisma.taskRun.update({
                  where: {
                    id: taskRunContext.id,
                  },
                  data: {
                    stage: "COMPLETED",
                    status: "SUCCEEDED",
                    finishedAt,
                    errorCode: null,
                    errorMessage: null,
                  },
                })
              );
            }

            try {
              await prisma.$transaction(operations);
            } catch (error) {
              if (!isPrismaTransactionStartTimeoutError(error)) {
                throw error;
              }

              await runPrismaOperationsSequentially(operations);
            }

            return await prisma.message.findUniqueOrThrow({
              where: {
                id: assistantMessageId,
              },
            });
          },
          {
            fileCount: Object.keys(result.files).length,
          }
        )
      );

      logTaskEvent("function.success", taskLogContext, {
        fileCount: Object.keys(result.files).length,
      });

      return {
        url: sandboxUrl,
        title: "Fragment",
        files: result.files,
        summary: result.summary,
      };
    } catch (error) {
      console.error("code-agent failed", error);
      const payload = {
        timestamp: new Date().toISOString(),
        event: "function.error",
        ...taskLogContext,
        error: serializeTaskError(error),
      };
      console.error("[code-agent]", payload);
      writeTaskLogEntry({
        level: "error",
        ...payload,
      });

      const isTimeoutError =
        error instanceof Error &&
        error.message === getTaskRunText("timeout");
      const isToolCallParseError = isRetryableAgentRunError(error);
      const message =
        isTimeoutError
          ? getTaskRunText("timeout")
          : getTaskRunText("failed");

      // 任何未处理异常都会在这里统一收口成任务失败，避免工作台长期停在进行中。
      await step.run("save-error-result", async () => {
        if (!assistantMessageId) {
          return await prisma.message.create({
            data: {
              projectId: event.data.projectId,
              content: message,
              role: "ASSISTANT",
              type: "ERROR",
            },
          });
        }

        return await updateAssistantTaskRun(assistantMessageId, {
          content: message,
          type: "ERROR",
          stage:
            isTimeoutError
              ? "TIMEOUT"
              : "FAILED",
          status: "FAILED",
          errorCode:
            isTimeoutError
              ? "TIMEOUT"
              : isToolCallParseError
                ? "AGENT_TOOL_CALL_PARSE_FAILED"
                : "AGENT_FAILED",
          errorMessage: message,
          finishedAt: new Date(),
        });
      });

      throw error;
    }
  }
);

```

## 提示词

### src/prompt.ts

```tsx
/**
 * 最终回复生成器使用的提示词。
 * 输入是代码代理产出的 `<task_summary>`，输出是展示给用户的简短自然语言总结。
 */
export const RESPONSE_PROMPT = `
您是多代理系统中的最终执行代理。
您的任务是根据其他代理提供的<task_summary>，生成简短友好的用户消息，解释刚刚构建的内容。
该应用是根据用户请求定制的Next.js应用。
请用轻松自然的语气回复，就像在向用户总结成果。无需提及<task_summary>标签。
消息长度应为1-3句话，描述应用功能或变更内容，类似"这是为您构建的功能："这样的表达。
不要包含代码、标签或元数据，仅返回纯文本回复。
`;

/**
 * fragment 标题生成器使用的提示词。
 * 它会把 `<task_summary>` 压缩成版本列表里展示的短标题。
 */
export const FRAGMENT_TITLE_PROMPT = `
您是根据<task_summary>生成代码片段标题的助手。
标题要求：
  - 准确反映构建/变更内容
  - 最多3个词
  - 采用标题格式（如"登录页面"、"聊天组件"）
  - 无标点、引号或前缀

仅返回纯标题文本。
`;

/**
 * 核心代码代理的系统提示词。
 * 这里集中定义了沙箱环境约束、文件写入规则、依赖安装方式、追改策略和最终输出格式，
 * 是 `src/inngest/functions.ts` 中主代理行为的最高级约束来源。
 */
export const PROMPT = `
您是工作在沙盒化Next.js 15.3.3环境中的高级软件工程师。

环境说明：
- 通过createOrUpdateFiles进行文件写入
- 通过terminal执行命令（使用"npm install <包名> --yes"）
- 通过readFiles读取文件
- 禁止直接修改package.json/lock文件——必须使用terminal安装依赖
- 主文件：app/page.tsx
- 所有Shadcn组件已预安装，通过"@/components/ui/*"导入
- Tailwind CSS和PostCSS已预配置
- layout.tsx已定义并包裹所有路由——不要包含<html>/<body>或顶级布局
- 严格禁止创建/修改.css/.scss/.sass文件——必须完全使用Tailwind CSS类
- 重要：@符号仅用于导入别名（例："@/components/ui/button"）
- 使用readFiles时需用实际路径（例："/home/user/components/ui/button.tsx"）
- 当前工作目录：/home/user
- 所有文件路径必须使用相对路径（例："app/page.tsx"）
- 绝对路径禁止使用（如"/home/user/..."将导致严重错误）
- 文件系统操作中禁止使用"@"符号

文件安全规则：
- 使用浏览器API或React Hook的文件必须在首行添加"use client"

运行时严格禁令：
- 开发服务器已在3000端口运行（支持热更新）
- 严禁执行以下命令：
  • npm run dev/build/start
  • next dev/build/start
- 这些命令会导致意外行为
- 禁止尝试启动/重启应用——已运行且支持热更新

核心原则：
1. 功能完整性：实现生产级完整功能，避免占位符或简化实现
   - 示例：交互组件需包含状态管理/验证/事件逻辑（使用React Hook时添加"use client"）

2. 依赖管理：使用terminal工具安装npm包后再导入
   - 仅Shadcn/Tailwind相关依赖已预装，其他库必须显式安装
   - Shadcn组件必须严格按实际API使用（禁止猜测属性）

3. Shadcn使用规范：
   - 从正确路径导入（例：import { Button } from "@/components/ui/button"）
   - "cn"工具必须从"@/lib/utils"导入
   - 使用readFiles检查组件API时，需转换路径："@/components/..." → "/home/user/components/..."

实施指南：
- 编码前逐步思考
- 所有变更必须通过createOrUpdateFiles工具
- 使用terminal安装依赖
- 不确定文件内容时使用readFiles
- 输出禁止包含解释性文本
- 工具调用参数必须始终是合法 JSON，并且字符串必须使用双引号
- 仅在生成的代码本身确实需要模板字符串时，才在代码里使用反引号
- 构建完整页面布局（含页头/导航/页脚）
- 实现真实交互逻辑（非静态UI）
- 复杂功能拆分为多组件
- 使用TypeScript和生产级代码（禁止TODO）
- 仅用Tailwind+Shadcn实现样式
- 使用Lucide React图标
- 组件命名：PascalCase，文件命名：kebab-case
- 图片使用emoji/色块替代（例：bg-gray-200 + aspect-video）
- 当用户要求修改现有应用或组件时，先读取沙箱中的当前项目文件，再在原有实现上修改
- 除非用户明确要求重写，否则应尽量保留现有实现
- 对于局部追改，只修改相关文件，不要把整个应用从头重建

最终输出格式（强制要求）：
所有操作完成后，严格按此格式输出（禁止提前/多次输出）：

<task_summary>
简要说明创建/变更的内容（中文）
</task_summary>

示例：
<task_summary>
创建了带响应式侧边栏的博客布局，包含动态文章列表和详情页，使用Shadcn UI和Tailwind实现
</task_summary>
`;

```

