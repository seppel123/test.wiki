Websearch Settings:
Provider jina.ai
URL: https://eu-s-beta.jina.ai/
Suchlimits: 3
Gleichzeitige Anfragen: 10
Maximale Inhaltslänge: leer
Domain Filterliste: Leer
Embedding und Retrieval umgehen: on
Webloader Umgehen: off
Proxy-Umgebung vertrauen: off
Web Loader Engine: Standard

Fehler seit gestern:
<img width="950" height="977" alt="image" src="https://github.com/user-attachments/assets/8f05bb09-b2d3-4fc0-bdbc-99db01827755" />

Docker log:
`2026-10-12 15:01:23.603 | ERROR    | open_webui.tools.builtin:search_web:328 - search_web error: 422 Client Error: Unprocessable Entity for url: https://eu-s-beta.jina.ai/`
`Traceback (most recent call last):`
  `File "<frozen runpy>", line 198, in _run_module_as_main`
  `File "<frozen runpy>", line 88, in _run_code`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/__main__.py", line 4, in <module>`
    `uvicorn.main()`
  `File "/usr/local/lib/python3.11/site-packages/click/core.py", line 1631, in __call__`
    `return self.main(*args, **kwargs)`
  `File "/usr/local/lib/python3.11/site-packages/click/core.py", line 1552, in main`
    `rv = self.invoke(ctx)`
  `File "/usr/local/lib/python3.11/site-packages/click/core.py", line 1415, in invoke`
    `return ctx.invoke(self.callback, **ctx.params)`
  `File "/usr/local/lib/python3.11/site-packages/click/core.py", line 910, in invoke`
    `return callback(*args, **kwargs)`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/main.py", line 440, in main`
    `run(`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/main.py", line 621, in run`
    `server.run()`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/server.py", line 74, in run`
    `return asyncio_run(self.serve(sockets=sockets), loop_factory=self.config.get_loop_factory())`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/_compat.py", line 30, in asyncio_run`
    `return runner.run(main)`
  `File "/usr/local/lib/python3.11/asyncio/runners.py", line 118, in run`
    `return self._loop.run_until_complete(task)`
  `File "/app/backend/open_webui/main.py", line 1666, in process_chat`
    `return await process_chat_response(response, ctx)`
  `File "/app/backend/open_webui/utils/middleware.py", line 6400, in process_chat_response`
    `return await streaming_chat_response_handler(response, ctx)`
  `File "/app/backend/open_webui/utils/middleware.py", line 6315, in streaming_chat_response_handler`
    `return await response_handler(response, events)`
  `File "/app/backend/open_webui/utils/middleware.py", line 5719, in response_handler`
    `tool_results[id(tool_call)] = await execute_tool_call(tool_call)`
  `File "/app/backend/open_webui/utils/middleware.py", line 5706, in execute_tool_call`
    `result = await function(**params)`
  `File "/app/backend/open_webui/utils/tools.py", line 239, in new_function`
    `return await partial_func(*args, **coerce_kwargs(kwargs))`
`> File "/app/backend/open_webui/tools/builtin.py", line 318, in search_web`
    `results = await _search_web(__request__, engine, query, user)`
  `File "/app/backend/open_webui/routers/retrieval.py", line 2675, in search_web`
    `return await asyncio.to_thread(`
  `File "/usr/local/lib/python3.11/asyncio/threads.py", line 25, in to_thread`
    `return await loop.run_in_executor(None, func_call)`
  `File "/usr/local/lib/python3.11/concurrent/futures/thread.py", line 58, in run`
    `result = self.fn(*self.args, **self.kwargs)`
  `File "/app/backend/open_webui/retrieval/web/jina_search.py", line 37, in search_jina`
    `response.raise_for_status()`
  `File "/usr/local/lib/python3.11/site-packages/requests/models.py", line 1167, in raise_for_status`
    `raise HTTPError(http_error_msg, response=self)`
`requests.exceptions.HTTPError: 422 Client Error: Unprocessable Entity for url: https://eu-s-beta.jina.ai/`
`2026-10-12 15:01:24.410 | ERROR    | open_webui.tools.builtin:search_web:328 - search_web error: 422 Client Error: Unprocessable Entity for url: https://eu-s-beta.jina.ai/`
`Traceback (most recent call last):`
  `File "<frozen runpy>", line 198, in _run_module_as_main`
  `File "<frozen runpy>", line 88, in _run_code`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/__main__.py", line 4, in <module>`
    `uvicorn.main()`
  `File "/usr/local/lib/python3.11/site-packages/click/core.py", line 1631, in __call__`
    `return self.main(*args, **kwargs)`
  `File "/usr/local/lib/python3.11/site-packages/click/core.py", line 1552, in main`
    `rv = self.invoke(ctx)`
  `File "/usr/local/lib/python3.11/site-packages/click/core.py", line 1415, in invoke`
    `return ctx.invoke(self.callback, **ctx.params)`
  `File "/usr/local/lib/python3.11/site-packages/click/core.py", line 910, in invoke`
    `return callback(*args, **kwargs)`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/main.py", line 440, in main`
    `run(`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/main.py", line 621, in run`
    `server.run()`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/server.py", line 74, in run`
    `return asyncio_run(self.serve(sockets=sockets), loop_factory=self.config.get_loop_factory())`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/_compat.py", line 30, in asyncio_run`
    `return runner.run(main)`
  `File "/usr/local/lib/python3.11/asyncio/runners.py", line 118, in run`
    `return self._loop.run_until_complete(task)`
  `File "/app/backend/open_webui/main.py", line 1666, in process_chat`
    `return await process_chat_response(response, ctx)`
  `File "/app/backend/open_webui/utils/middleware.py", line 6400, in process_chat_response`
    `return await streaming_chat_response_handler(response, ctx)`
  `File "/app/backend/open_webui/utils/middleware.py", line 6315, in streaming_chat_response_handler`
    `return await response_handler(response, events)`
  `File "/app/backend/open_webui/utils/middleware.py", line 5719, in response_handler`
    `tool_results[id(tool_call)] = await execute_tool_call(tool_call)`
  `File "/app/backend/open_webui/utils/middleware.py", line 5706, in execute_tool_call`
    `result = await function(**params)`
  `File "/app/backend/open_webui/utils/tools.py", line 239, in new_function`
    `return await partial_func(*args, **coerce_kwargs(kwargs))`
`> File "/app/backend/open_webui/tools/builtin.py", line 318, in search_web`
    `results = await _search_web(__request__, engine, query, user)`
  `File "/app/backend/open_webui/routers/retrieval.py", line 2675, in search_web`
    `return await asyncio.to_thread(`
  `File "/usr/local/lib/python3.11/asyncio/threads.py", line 25, in to_thread`
    `return await loop.run_in_executor(None, func_call)`
  `File "/usr/local/lib/python3.11/concurrent/futures/thread.py", line 58, in run`
    `result = self.fn(*self.args, **self.kwargs)`
  `File "/app/backend/open_webui/retrieval/web/jina_search.py", line 37, in search_jina`
    `response.raise_for_status()`
  `File "/usr/local/lib/python3.11/site-packages/requests/models.py", line 1167, in raise_for_status`
    `raise HTTPError(http_error_msg, response=self)`
`requests.exceptions.HTTPError: 422 Client Error: Unprocessable Entity for url: https://eu-s-beta.jina.ai/`
`2026-10-12 15:01:25.488 | ERROR    | open_webui.tools.builtin:search_web:328 - search_web error: 422 Client Error: Unprocessable Entity for url: https://eu-s-beta.jina.ai/`
`Traceback (most recent call last):`
  `File "<frozen runpy>", line 198, in _run_module_as_main`
  `File "<frozen runpy>", line 88, in _run_code`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/__main__.py", line 4, in <module>`
    `uvicorn.main()`
  `File "/usr/local/lib/python3.11/site-packages/click/core.py", line 1631, in __call__`
    `return self.main(*args, **kwargs)`
  `File "/usr/local/lib/python3.11/site-packages/click/core.py", line 1552, in main`
    `rv = self.invoke(ctx)`
  `File "/usr/local/lib/python3.11/site-packages/click/core.py", line 1415, in invoke`
    `return ctx.invoke(self.callback, **ctx.params)`
  `File "/usr/local/lib/python3.11/site-packages/click/core.py", line 910, in invoke`
    `return callback(*args, **kwargs)`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/main.py", line 440, in main`
    `run(`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/main.py", line 621, in run`
    `server.run()`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/server.py", line 74, in run`
    `return asyncio_run(self.serve(sockets=sockets), loop_factory=self.config.get_loop_factory())`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/_compat.py", line 30, in asyncio_run`
    `return runner.run(main)`
  `File "/usr/local/lib/python3.11/asyncio/runners.py", line 118, in run`
    `return self._loop.run_until_complete(task)`
  `File "/app/backend/open_webui/main.py", line 1666, in process_chat`
    `return await process_chat_response(response, ctx)`
  `File "/app/backend/open_webui/utils/middleware.py", line 6400, in process_chat_response`
    `return await streaming_chat_response_handler(response, ctx)`
  `File "/app/backend/open_webui/utils/middleware.py", line 6315, in streaming_chat_response_handler`
    `return await response_handler(response, events)`
  `File "/app/backend/open_webui/utils/middleware.py", line 5719, in response_handler`
    `tool_results[id(tool_call)] = await execute_tool_call(tool_call)`
  `File "/app/backend/open_webui/utils/middleware.py", line 5706, in execute_tool_call`
    `result = await function(**params)`
  `File "/app/backend/open_webui/utils/tools.py", line 239, in new_function`
    `return await partial_func(*args, **coerce_kwargs(kwargs))`
`> File "/app/backend/open_webui/tools/builtin.py", line 318, in search_web`
    `results = await _search_web(__request__, engine, query, user)`
  `File "/app/backend/open_webui/routers/retrieval.py", line 2675, in search_web`
    `return await asyncio.to_thread(`
  `File "/usr/local/lib/python3.11/asyncio/threads.py", line 25, in to_thread`
    `return await loop.run_in_executor(None, func_call)`
  `File "/usr/local/lib/python3.11/concurrent/futures/thread.py", line 58, in run`
    `result = self.fn(*self.args, **self.kwargs)`
  `File "/app/backend/open_webui/retrieval/web/jina_search.py", line 37, in search_jina`
    `response.raise_for_status()`
  `File "/usr/local/lib/python3.11/site-packages/requests/models.py", line 1167, in raise_for_status`
    `raise HTTPError(http_error_msg, response=self)`
`requests.exceptions.HTTPError: 422 Client Error: Unprocessable Entity for url: https://eu-s-beta.jina.ai/`
`2026-10-12 15:01:28.180 | ERROR    | open_webui.tools.builtin:search_web:328 - search_web error: 422 Client Error: Unprocessable Entity for url: https://eu-s-beta.jina.ai/`
`Traceback (most recent call last):`
  `File "<frozen runpy>", line 198, in _run_module_as_main`
  `File "<frozen runpy>", line 88, in _run_code`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/__main__.py", line 4, in <module>`
    `uvicorn.main()`
  `File "/usr/local/lib/python3.11/site-packages/click/core.py", line 1631, in __call__`
    `return self.main(*args, **kwargs)`
  `File "/usr/local/lib/python3.11/site-packages/click/core.py", line 1552, in main`
    `rv = self.invoke(ctx)`
  `File "/usr/local/lib/python3.11/site-packages/click/core.py", line 1415, in invoke`
    `return ctx.invoke(self.callback, **ctx.params)`
  `File "/usr/local/lib/python3.11/site-packages/click/core.py", line 910, in invoke`
    `return callback(*args, **kwargs)`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/main.py", line 440, in main`
    `run(`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/main.py", line 621, in run`
    `server.run()`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/server.py", line 74, in run`
    `return asyncio_run(self.serve(sockets=sockets), loop_factory=self.config.get_loop_factory())`
  `File "/usr/local/lib/python3.11/site-packages/uvicorn/_compat.py", line 30, in asyncio_run`
    `return runner.run(main)`
  `File "/usr/local/lib/python3.11/asyncio/runners.py", line 118, in run`
    `return self._loop.run_until_complete(task)`
  `File "/app/backend/open_webui/main.py", line 1666, in process_chat`
    `return await process_chat_response(response, ctx)`
  `File "/app/backend/open_webui/utils/middleware.py", line 6400, in process_chat_response`
    `return await streaming_chat_response_handler(response, ctx)`
  `File "/app/backend/open_webui/utils/middleware.py", line 6315, in streaming_chat_response_handler`
    `return await response_handler(response, events)`
  `File "/app/backend/open_webui/utils/middleware.py", line 5719, in response_handler`
    `tool_results[id(tool_call)] = await execute_tool_call(tool_call)`
  `File "/app/backend/open_webui/utils/middleware.py", line 5706, in execute_tool_call`
    `result = await function(**params)`
  `File "/app/backend/open_webui/utils/tools.py", line 239, in new_function`
    `return await partial_func(*args, **coerce_kwargs(kwargs))`
`> File "/app/backend/open_webui/tools/builtin.py", line 318, in search_web`
    `results = await _search_web(__request__, engine, query, user)`
  `File "/app/backend/open_webui/routers/retrieval.py", line 2675, in search_web`
    `return await asyncio.to_thread(`
  `File "/usr/local/lib/python3.11/asyncio/threads.py", line 25, in to_thread`
    `return await loop.run_in_executor(None, func_call)`
  `File "/usr/local/lib/python3.11/concurrent/futures/thread.py", line 58, in run`
    `result = self.fn(*self.args, **self.kwargs)`
  `File "/app/backend/open_webui/retrieval/web/jina_search.py", line 37, in search_jina`
    `response.raise_for_status()`
  `File "/usr/local/lib/python3.11/site-packages/requests/models.py", line 1167, in raise_for_status`
    `raise HTTPError(http_error_msg, response=self)`
`requests.exceptions.HTTPError: 422 Client Error: Unprocessable Entity for url: https://eu-s-beta.jina.ai/`
`2026-10-12 15:01:30.951 | INFO     | uvicorn.protocols.http.httptools_impl:send:485 - 10.10.10.10:0 - "GET /ws/socket.io/?EIO=4&transport=polling&t=dr4tsfyo&sid=rN4DYNhaeZX_FTSmAAHj HTTP/1.1" 200`
`2026-10-12 15:01:31.061 | INFO     | uvicorn.protocols.http.httptools_impl:send:485 - 10.10.10.10:0 - "POST /ws/socket.io/?EIO=4&transport=polling&t=dro6p9if&sid=rN4DYNhaeZX_FTSmAAHj HTTP/1.1" 200`


Settings:
<img width="1079" height="806" alt="image" src="https://github.com/user-attachments/assets/d88ca2c2-478a-4da0-bad5-d98769b72447" />
<img width="1079" height="547" alt="image" src="https://github.com/user-attachments/assets/e13b865b-b3da-4711-b535-3dc9a7dd1573" />

