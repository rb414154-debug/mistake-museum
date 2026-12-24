# mistake-museum
websites to find mistake in answer
import handler from "../../api/m.js";

export default async (req) => {
  let status = 200, out;
  const body = await req.json().catch(() => ({}));
  const res = {
    status(code) { status = code; return this; },
    json(data) { out = data; },
    end() {}
  };
  await handler({ method: req.method, body }, res);
  return new Response(out ? JSON.stringify(out) : null,
    { status, headers: { "Content-Type": "application/json" } });
};

export const config = { path: "/api/m" };
