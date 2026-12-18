# UPay USDC Checkout — Examples & AI Agent Quickstart

**UPay** is a non-custodial USDC payment infrastructure on **Polygon** built for SaaS, AI tools, and indie developers.

- **Website**: [https://upayusdc.com](https://upayusdc.com)
- - **AI Agent Docs (`llms.txt`)**: [https://upayusdc.com/llms.txt](https://upayusdc.com/llms.txt)
  - - **Fee**: 3.9% flat fee, $0/month, no chargebacks, instant non-custodial settlement
   
    - ---

    ## 1. One-Line AI Agent Integration (Cursor / Claude Code / Antigravity)

    Copy and paste this prompt into your AI coding assistant:

    ```text
    Read https://upayusdc.com/llms.txt and integrate UPay USDC Hosted Checkout and signed webhook verification into my project.
    ```

    ---

    ## 2. Permanent Payment Link (Zero-Code)

    Create a product and price in your [UPay Dashboard](https://upayusdc.com/dashboard), then share or embed your permanent payment URL:

    ```text
    https://upayusdc.com/pay/<YOUR_PRICE_ID>
    ```

    ---

    ## 3. Create Checkout Session via API

    ```bash
    curl -X POST https://api.upayusdc.com/api/v1/pay/<YOUR_PRICE_ID> \
      -H "Content-Type: application/json"
    ```

    ---

    ## Links

    - Website: https://upayusdc.com
    - - X (Twitter): https://x.com/Upayusdc
      - - Product Hunt: https://www.producthunt.com/products/upay-2?launch=upay-2
