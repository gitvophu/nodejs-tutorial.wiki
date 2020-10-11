Cách debug NodeJS
Cách 1: Sử dụng Chrome

B1: 
- Chạy lệnh start server với tham số --inspect
`node --inspect index.js`

B2: 
- Mở trình duyệt, gõ `chrome://inspect` 
- Bấm chọn vào server node muốn debug

Cách 2: Sử dụng VS code
B1:
- Chọn debug trên VS code
- Chọn Add configuration
- Chọn NodeJS: Attach to Process id
- Start server -> Debug 

