```java
import net.jlxxw.wechat.component.listener.AbstractWeiXinEventListener;
import net.jlxxw.wechat.dto.message.AbstractWeiXinMessage;
import net.jlxxw.wechat.enums.WeiXinEventTypeEnum;
import net.jlxxw.wechat.response.WeiXinMessageResponse;
import org.springframework.stereotype.Component;

/**
 * 简单的事件监听器
 * @author chunyang.leng
 * @date 2021-12-19 7:08 下午
 */
@Component
public class SubscribeEventMessageListener extends AbstractWeiXinEventListener {
    /**
     * 支持的事件类型
     *
     * @return
     */
    @Override
    public WeiXinEventTypeEnum supportEventType() {
        return WeiXinEventTypeEnum.SUBSCRIBE;
    }

    /**
     * 处理微信消息 ,return null时，会转换为 "" 返回到微信服务器
     *
     * @param abstractWeiXinMessage
     * @return
     */
    @Override
    public WeiXinMessageResponse handler(AbstractWeiXinMessage abstractWeiXinMessage) {
        return WeiXinMessageResponse.buildText(supportEventType().getDescription() + " done");
    }
}
```