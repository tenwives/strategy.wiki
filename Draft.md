`
import java.util.concurrent.TimeUnit;
import java.util.function.Function;

public enum CMD {
    SLOW("慢", strategy -> {
        String result = "好的，我慢一点。当前时间跨度是：" + TimeUnit.MILLISECONDS.toMinutes(strategy.getTimeGap())
            + "分钟。";
        strategy.setTimeGap(TimeUnit.MINUTES.toMillis(15));
        result += "已调整为：" + TimeUnit.MILLISECONDS.toMinutes(strategy.getTimeGap()) + "分钟。";
        return result;
    }),
    FAST("快", strategy -> {
        String result = "好的，我快一点。当前时间跨度是：" + TimeUnit.MILLISECONDS.toMinutes(strategy.getTimeGap())
            + "分钟。";
        strategy.setTimeGap(TimeUnit.MINUTES.toMillis(1));
        result += "已调整为：" + TimeUnit.MILLISECONDS.toMinutes(strategy.getTimeGap()) + "分钟。";
        return result;
    }),
    SAFE("安全", strategy -> {
        String result = "上次价格" + predict(strategy.lastPrice, strategy);
        result += " 如果上涨至" + predict(strategy.lastPrice + strategy.priceDiff, strategy);
        result += " 如果下跌至" + predict(strategy.lastPrice - strategy.priceDiff, strategy);
        return result;
    });

    private String command;

    private Function<Strategy, String> adjust;

    CMD(String command, Function<Strategy, String> adjust) {
        this.command = command;
        this.adjust = adjust;
    }

    private static String predict(double price, Strategy strategy) {
        return price + "：" + (strategy.safe(price) ? "安全" : "危险");
    }

    public static String request(String command, Strategy strategy) {
        for(CMD cmd : values()) {
            if(command.contains(cmd.command)) {
                return cmd.adjust.apply(strategy);
            }
        }
        return "我没理解";
    }
}
`