<p align="center">
  <img src="https://huggingface.co/spaces/gmicloudinc/README/resolve/main/hero.jpg" alt="GMI Cloud" width="100%">
</p>

<h1 align="center">GMI Cloud</h1>

<p align="center">
  <b>One cloud for compute, inference, and agents.</b>
</p>

<p align="center">
  <a href="https://www.gmicloud.ai">Website</a> ·
  <a href="https://docs.gmicloud.ai">Docs</a> ·
  <a href="https://console.gmicloud.ai">Console</a> ·
  <a href="https://www.gmicloud.ai/blog">Blog</a> ·
  <a href="https://discord.gg/TkBT7r2D97">Discord</a>
</p>

---

GMI Cloud is an AI-native GPU cloud built on NVIDIA H200 and B200. We run serverless and dedicated inference endpoints, managed Kubernetes clusters, bare-metal GPU servers, and a marketplace for deployable agents — so teams can move from prototype to production without provisioning infrastructure.

Our inference API is OpenAI-compatible. Swap the endpoint and key, and your existing code works.

```bash
curl https://api.gmi-serving.com/v1/chat/completions \
  -H "Authorization: Bearer $GMI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "deepseek-ai/DeepSeek-V3.2",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

---

## 🔑 Key Projects

- **[python-sdk](https://github.com/GMISWE/python-sdk)** — Official Python SDK for the GMI Cloud API.
- **[ai-sdk-provider-gmicloud](https://github.com/GMISWE/ai-sdk-provider-gmicloud)** — GMI Cloud provider for the Vercel AI SDK.
- **[tinker-cloud](https://github.com/GMISWE/tinker-cloud)** — Reinforcement learning experiments on GMI infrastructure.
- **[chatbot](https://github.com/GMISWE/chatbot)** — Reference chatbot implementation built on GMI inference.

Browse everything in [Repositories](https://github.com/orgs/GMISWE/repositories).

---

## 📚 Resources

| | |
|---|---|
| **Website** | [www.gmicloud.ai](https://www.gmicloud.ai) |
| **Documentation** | [docs.gmicloud.ai](https://docs.gmicloud.ai) |
| **Console** | [console.gmicloud.ai](https://console.gmicloud.ai) |
| **API Reference** | [API Introduction](https://docs.gmicloud.ai/api-reference/introduction) |
| **Quickstart** | [Get started in three steps](https://docs.gmicloud.ai/quickstart) |
| **Blog** | [GMI Cloud Blog](https://www.gmicloud.ai/blog) |
| **Support** | [support@gmicloud.ai](mailto:support@gmicloud.ai) |

---

## 🤝 Join the Community

Ask questions, share what you're building, and hear about new models and events first.

- 💬 **Discord** — [Join the GMI Cloud Discord](https://discord.gg/TkBT7r2D97)
- 𝕏 **X** — [@gmi_cloud](https://x.com/gmi_cloud)
- ▶️ **YouTube** — [@GMICloud](https://www.youtube.com/@GMICloud)
- 💼 **LinkedIn** — [GMI Cloud](https://www.linkedin.com/company/gmi-cloud-ai)
- 📅 **Events & Hackathons** — [Developer events and hackathons](https://www.gmicloud.ai/en/company/events)

---

## 📄 License

Unless otherwise noted, projects in this organization are released under permissive open source licenses. See each repository for its specific license.

---

<p align="center">
  <b>Build AI Without Limits.</b>
</p>
