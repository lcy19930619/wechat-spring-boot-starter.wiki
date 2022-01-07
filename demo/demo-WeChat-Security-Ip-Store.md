```java

import net.jlxxw.wechat.security.WeChatSecurityIpStore;

import java.util.HashSet;
import java.util.List;
import java.util.Set;
import org.springframework.stereotype.Component;

/**
 * @author chunyang.leng
 * @date 2021-12-21 2:32 下午
 */
@Component
public class MyStore implements WeChatSecurityIpStore {
        
    // todo 可以更换为redis / MySQL等非内存数据库，用于解决集群共享问题
    private Set<String> ipStore = new HashSet<>();

    /**
     * 新增一个微信的服务器ip
     *
     * @param ip 微信服务器ip
     */
    @Override
    public void addSecurityIp(String ip) {
        ipStore.add(ip);
    }

    /**
     * 判断当前访问ip是否是安全的
     *
     * @param ip
     * @return
     */
    @Override
    public boolean isSecurityIp(String ip) {
        return ipStore.contains(ip);
    }

    /**
     * 新增一组微信的服务器ip
     *
     * @param ipList 微信服务器ip
     */
    @Override
    public void addSecurityIp(List<String> ipList) {
        ipStore.addAll(ipList);
    }
}
```