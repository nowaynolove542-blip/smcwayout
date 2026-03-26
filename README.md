@SpringBootApplication
public class SmcApplication {
    public static void main(String[] args) {
        SpringApplication.run(SmcApplication.class, args);
    }
}
public class Candle {
    public long time;
    public double open, high, low, close;
}
public class Signal {
    public String type;
    public double entry;
    public double sl;
    public double tp;
    public boolean highProbability;
}
@Service
public class SMCService {

    public boolean detectMSS(List<Candle> candles) {
        if (candles.size() < 5) return false;

        Candle last = candles.get(candles.size()-1);
        Candle prev = candles.get(candles.size()-2);

        return last.high > prev.high || last.low < prev.low;
    }

    public boolean detectStopHunt(List<Candle> candles) {
        Candle last = candles.get(candles.size()-1);
        Candle prev = candles.get(candles.size()-2);

        return (last.high > prev.high && last.close < prev.high) ||
               (last.low < prev.low && last.close > prev.low);
    }

    public boolean hasFVG(List<Candle> candles) {
        for (int i = 2; i < candles.size(); i++) {
            if (candles.get(i).low > candles.get(i-2).high) return true;
        }
        return false;
    }
}
@Service
public class SignalService {

    @Autowired
    private SMCService smc;

    @Autowired
    private AIService ai;

    public Signal generate(List<Candle> candles) {

        boolean mss = smc.detectMSS(candles);
        boolean hunt = smc.detectStopHunt(candles);
        boolean fvg = smc.hasFVG(candles);

        if (mss && hunt && fvg) {

            Signal s = new Signal();
            Candle last = candles.get(candles.size()-1);

            if (last.close > last.open) {
                s.type = "BUY";
                s.entry = last.close;
                s.sl = last.low;
                s.tp = last.close * 1.03;
            } else {
                s.type = "SELL";
                s.entry = last.close;
                s.sl = last.high;
                s.tp = last.close * 0.97;
            }

            s.highProbability = ai.filter(candles, s);
            return s;
        }

        return null;
    }
}
@Service
public class AIService {

    public boolean filter(List<Candle> candles, Signal signal) {

        int score = 0;

        // Trend strength
        if (candles.get(candles.size()-1).close >
            candles.get(candles.size()-10).close) score++;

        // Volatility expansion
        if ((candles.get(candles.size()-1).high -
             candles.get(candles.size()-1).low) >
             (candles.get(candles.size()-2).high -
              candles.get(candles.size()-2).low)) score++;

        // Confirmation
        if (signal.type.equals("BUY")) score++;
        if (signal.type.equals("SELL")) score++;

        return score >= 2;
    }
}
@Service
public class MarketDataService {

    public List<Candle> getCryptoData() {
        // Replace with real API parsing
        return new ArrayList<>();
    }

    public List<Candle> getForexData() throws Exception {
        Process p = Runtime.getRuntime().exec("python mt5_bridge.py");

        Scanner s = new Scanner(p.getInputStream()).useDelimiter("\\A");
        String json = s.hasNext() ? s.next() : "";

        // parse JSON → Candle list
        return new ArrayList<>();
    }
}
@RestController
@RequestMapping("/api")
@CrossOrigin
public class MarketController {

    @Autowired
    private MarketDataService data;

    @Autowired
    private SignalService signals;

    @GetMapping("/signal")
    public Signal getSignal() throws Exception {

        List<Candle> candles = data.getForexData(); // or crypto

        return signals.generate(candles);
    }
}
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {

    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws").setAllowedOrigins("*");
    }

    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.enableSimpleBroker("/topic");
    }
}
