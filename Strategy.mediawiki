
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;

public abstract class Strategy {
    public double goldenRatio = 1.618;
    /**
     * 标准单笔大小
     */
    public double unitAmt;

    /**
     * 超过时间差允许投资
     */
    public long timeGap;

    /**
     * 超过价格差允许投资
     */
    public double priceDiff;

    /**
     * 盈利率：2%
     */
    public double winRatio;

    /**
     * 限额，超过就不能加仓了。清仓之后这个又重新计算
     */
    public double limitedValue;

    /**
     * 已投入金额
     */
    public double investedValue;

    /**
     * 上次价格
     */
    public double lastPrice;

    /**
     * 阈值：可以决定下注的大小
     */
    public double threshold;

    /**
     * 安全：在安全边界之内可以投资，超出范围要放慢脚步并且及时减仓
     */
    public Safety safety;

    public Mode mode;
    public Asset asset;
    public Account account;

    public Api api;


    /**
     * 策略应用
     * @param input 输入
     */
    public List<Action> apply(INPUT input) {
        this.lastPrice = input.price;
        List<Action> result = new ArrayList<>();
        // 安全吗？
        if(safe(input.price)) {
            // 安全系数是多少？
            // 如果小于需要停止吗？
            double weight = margin(input.price);
            if(weight < threshold) {
                // 什么也不做会更好吗？
                System.out.println("危险区");
            } else {
                // 足够安全那么才投资
                // 可以加仓吗？时间跨度满足条件了吗？价格差满足条件了吗？最近一次价格差够盈利吗？
                // 不同的策略不同的操作？
                buy(input).ifPresent(result::add);
                sell(input).ifPresent(result::add);
            }
        } else {
            // 不安全需要切换到Rescue模式吗？
            // api.alert(safety, input);
            System.out.println("不安全");
        }
        api.save(result);
        return result;
    }

    public abstract boolean safe(double price);
    public abstract double margin(double price);
    public abstract Optional<Action> sell(INPUT input);
    public abstract Optional<Action> buy(INPUT input);

}
