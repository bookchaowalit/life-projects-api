# 06 — C4 Container

life-projects-api เป็นบริการเดี่ยวหนึ่งเรื่อง (Projects and portfolio) มีฐานข้อมูลของตัวเอง โค้ดร่วมมาจาก `platform-cellkit` 2.0.2 ที่ล็อกรุ่นไว้ repo นี้ไม่มีโค้ด API กลางของตัวเอง ถือ `cell.yaml`, migrations, ไฟล์สำหรับปล่อยงาน ขั้นตอนธุรกิจอยู่ใน [01](01-business-process.md)

อ่านจาก commit `44b06d6cc0` เมื่อ 2026-12-31

```mermaid
flowchart TB
  CALLER["ผู้เรียก: เว็บ, MCP, งานอัตโนมัติ (ถือ token ของตัวเอง)"]
  subgraph RW["Railway project life-projects-api (Docker image เดียว)"]
    API["projects-api: FastAPI, healthcheck /health, หลับเมื่อไม่มีคนใช้"]
    PUB["projects-publisher: projects-publish, cron 5 * * * * UTC, จบแล้วปิด"]
  end
  subgraph LOCAL["เครื่องของเจ้าของ"]
    MCP["projects-mcp: stdio"]
    DBT["projects-db: migrate, provision"]
  end
  DB[("Neon Postgres: 7 ตารางข้อมูล, outbox, RLS ต่อ workspace")]
  EP["empire-platform: สิทธิ์ การบันทึกการทำงาน audit"]
  CALLER -->|HTTPS, Bearer JWT| API
  MCP -->|HTTPS, token ของผู้เรียก| API
  API -->|role projects_api| DB
  API -->|decide ก่อนอ่าน, execution รอบการเขียน| EP
  DBT -->|role projects_migrator| DB
  API -->|graph events ทันทีหลังเขียน เมื่อมี publisher token| EP
  PUB -->|role projects_publisher| DB
  PUB -->|graph events ที่ค้าง| EP
```

## ส่วนประกอบ

| ส่วน | รันที่ไหน | ทำอะไร |
|---|---|---|
| `projects-api` | Railway | API ของทุกทรัพยากรด้านล่าง ตรวจ JWT เอง แล้วถามสิทธิ์ที่ empire-platform |
| `projects-publisher` | Railway cron `5 * * * *` UTC | ส่ง event ใน outbox ที่ยังไม่ถึงปลายทาง เฉพาะ workspace ของ publisher token |
| `projects-mcp` | เครื่องที่เปิด MCP | เครื่องมือ `projects.<resource>.*` เรียก API ด้วย token ของผู้เรียก |
| `projects-db` | เครื่องของเจ้าของ | สร้างฐานข้อมูลและรัน migration ไม่ได้รันเองตอนปล่อย |

## ข้อมูล

| ทรัพยากร | เส้นทาง | ตาราง | ส่ง event |
|---|---|---|---|
| project | `/v1/projects` | `projects` | ใช่ |
| project-repo | `/v1/project-repos` | `project_repos` | ไม่ |
| portfolio-context | `/v1/portfolio-contexts` | `portfolio_contexts` | ใช่ |
| project-context-link | `/v1/project-context-links` | `project_context_links` | ไม่ |
| work-item | `/v1/work-items` | `work_items` | ใช่ |
| work-item-task-link | `/v1/work-item-task-links` | `work_item_task_links` | ไม่ |
| work-item-goal-task-link | `/v1/work-item-goal-task-links` | `work_item_goal_task_links` | ไม่ |

ความสัมพันธ์ในฐานข้อมูลเดียวกัน (foreign key):

```mermaid
erDiagram
  project ||--o{ project : "parent_project_id"
  project ||--o{ project_repo : "project_id"
  portfolio_context ||--o{ portfolio_context : "parent_context_id"
  project ||--o{ project_context_link : "project_id"
  portfolio_context ||--o{ project_context_link : "context_id"
  project ||--o{ work_item : "project_id"
  work_item ||--o{ work_item : "parent_item_id"
  work_item ||--o{ work_item_task_link : "work_item_id"
  work_item ||--o{ work_item_goal_task_link : "work_item_id"
```

ช่องที่เก็บ id ไว้เฉย ๆ ไม่มีใครตรวจว่ามีจริง: `work-item.goal_id`, `work-item-task-link.task_id`, `work-item-goal-task-link.goal_task_id`

## เมื่อบางส่วนล่ม

| ล่ม | ผล |
|---|---|
| empire-platform | อ่านและเขียนไม่ได้ (503) ตั้งใจให้เป็นแบบนี้ เพราะไม่รู้สิทธิ์ก็ไม่ให้ผ่าน `/health` ยังตอบปกติ |
| ฐานข้อมูล Neon | อ่านและเขียนไม่ได้ `/health` ยังตอบปกติ เพราะบอกแค่ว่าโปรแกรมเปิดอยู่ `platform-cellkit` 2.0.2 ยังไม่มี `/readyz` ที่ตรวจฐานข้อมูล |
| เฉพาะส่วนรับ event ของ empire-platform | การเขียนสำเร็จตามปกติ event ค้างใน outbox แล้วส่งใหม่ในรอบถัดไป เฉพาะ workspace ของ publisher token |

## ปล่อยและย้อนกลับ

รวมเข้า `main` แล้ว Railway ปล่อยเองหลัง CI ผ่าน ทุกบริการอยู่ Singapore ใกล้ฐานข้อมูล ย้อนกลับด้วยการ redeploy รุ่นก่อนใน Railway ส่วน migration เพิ่มไฟล์ใหม่ต่อท้ายเท่านั้น จึงไม่ย้อนตามโค้ด

Sources: `cell.yaml`, `pyproject.toml`, `.railway/railway.ts`, `Dockerfile`, `db/roles.sql`, `migrations/`; `platform-cellkit` 2.0.2: `app.py`, `platform.py`, `db.py`, `publisher.py`
