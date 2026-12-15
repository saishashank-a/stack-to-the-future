# Framework checklists

Read the files these point to; don't infer wiring you haven't seen. When something is built dynamically and you can't follow it, add a `todo` flag on the file saying the link may be missing.

## Any language

- Entry points: `main` functions, `if __name__ == "__main__"`, CLI frameworks (`click`, `typer`, `argparse`, `commander`, `yargs`), `package.json` `scripts` and `bin`, `pyproject.toml` `[project.scripts]`.
- Status machines: an enum or set of string constants named like `*Status`, `*State`, `*Stage`, and the places that assign them. Each assignment from one value to another is a transition. A value nothing ever assigns is a `missing_transition` flag.
- Permission checks: comparisons against roles, `is_admin`/`is_staff`-style flags, ownership checks (`obj.owner_id == user.id`), and anything returning or raising 401/403.

## FastAPI

- Routes: `@app.get/post/put/patch/delete(...)` and `@router.<method>(...)`. The full path is every `include_router(router, prefix=...)` prefix on the way down plus the router's own `APIRouter(prefix=...)` plus the decorator path. A router included in two places has two full paths; keep both.
- `Depends(...)` / `Security(...)`: follow the chain; a dependency that raises 401/403 or checks a role is a permission check on every route using it.
- `BackgroundTasks.add_task(fn, ...)`: a handoff from the route to `fn`.
- Middleware (`app.add_middleware`, `@app.middleware`) is foundation unless it makes a business decision.

## Celery

- Tasks: `@app.task`, `@shared_task`, `@celery.task`. Callers: `.delay(...)`, `.apply_async(...)`, `send_task("name", ...)` (match by task name).
- Schedules: `beat_schedule = {...}`, `CELERYBEAT_SCHEDULE`, `CELERY_BEAT_SCHEDULE`, `conf.update(beat_schedule=...)`. Each entry is an entry point ("System, every day at 9").

## SQLAlchemy / SQLModel

- Models: classes with `__tablename__`, subclasses of `Base`/`DeclarativeBase`, `SQLModel, table=True`.
- Enum-typed columns (`Column(Enum(X))`, `Mapped[X]` where `X` is an enum) link a model to a status machine.
- Event hooks: `@listens_for(Model, "after_insert")`, `event.listen(Model, "...", fn)`. Each is a handoff from the model to the listener.

## Next.js App Router

- Only folders under `app/` (or `src/app/`) in a project whose `package.json` depends on `next`.
- URL = folder chain under `app/`, dropping route groups `(name)` and slots `@name`; `[id]` stays as a parameter.
- `page.tsx`/`page.js`: a screen. `route.ts`: handlers named `GET`, `POST`, etc. `layout.tsx`: foundation unless it checks access.
- Server actions: functions in a file starting `"use server"`, or an `async` function whose body starts `"use server"`. Find where forms or components call them.
- `middleware.ts` at the root: a permission check if it redirects unauthenticated users.
