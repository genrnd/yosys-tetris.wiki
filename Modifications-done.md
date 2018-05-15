This project purpose is to modify and adapt **yafpgatetris** code to make it friendly to current version of **Yosys** framework. Below is a description of major modifications we had to implement.

Most modifications refer to support of multi-dimentional and composite data types in **Yosys**. One and only multi-dimentional data type supported should be written like this

  reg [3:0] mem [0:15] [0:15];
  always @(posedge clk) begin
    y <= mem[a][b];
    mem[a][b] <= c;
  end
В то время, как в проекте yafpgatetris используются многомерные packed vectors, позволяющие получать доступ не толькло к отдельным элементам, но и к целым срезам массива.

Warning, important ВАЖНО: Пробел между квадратными скобками ОБЯЗАТЕЛЕН, это странная особенность парсера Yosys.